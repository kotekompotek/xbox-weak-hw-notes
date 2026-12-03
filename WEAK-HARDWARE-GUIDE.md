# Running GTA VI on 8 GB RAM + 2 GB VRAM: the complete guide

Distilled from thirteen controlled boots on i5-8300H / GTX 1050 2 GB / 8 GB
RAM / Windows 10, VIctory-Hydra (ToLIManl fork), December 2026. This is the
only documented path that reaches the world on this hardware class.

## The result chain

| stage | outcome |
|---|---|
| menus, account wizard, loading screens | 30-144 fps, fully interactive |
| world loading spike | survived (all default-config attempts die at minute 7-9) |
| opening scene | renders: sunset coast, ocean, vegetation |
| frame rate in-world | 0.2-1.2 fps, recovering as thrash subsides |

## Prerequisites

1. VIctory-Hydra built with the Microsoft D3D12 Agility runtime beside
   victory.exe (inbox Windows 10 D3D12 stops at SM 6.5 — get-d3d12 handles it)
2. `victory preload --used` at least once, ideally with
   `VICTORY_WARM_SHARED=1` so the host pipeline library is actually filled
   (off by default — see PIPELINE-LIBRARY-ANALYSIS.md)

## The launch command

```
victory play --series-s --res 1080to1440 --fps 30 \
  --set VICTORY_STREAM_POOL_MB=1536 \
  --set VICTORY_WORLD_DIST_SCALE=0.2 \
  --set VICTORY_LOW_SHADOWS=1 \
  --set VICTORY_TEXTURE_EDGE_MAX=1024 \
  --set VICTORY_TEXTURE_BUDGET_MB=1200 \
  --set VICTORY_LOWSPEC_ADAPTIVE=1 \
  --set VICTORY_WINDOWS_BAR_MB=0 \
  --set VICTORY_SEND_BAR=0 \
  --set VICTORY_WAIT_RESIDENT=textures \
  --set VICTORY_LIBRARY_SAVE_MADE=50 \
  --set VICTORY_WINDOW_KB=256 \
  --set VICTORY_LATE_WAIT_LISTS=64 \
  <path to game_scarlett_master.exe>
```

**CRITICAL**: the switches must go through `--set` (or victory-settings.txt).
Shell environment variables in front of `victory play` are silently deleted
by the launcher's environment purge (ENV-PURGE-TRAP.md). Weeks of experiments
were invalidated by this — verify `engine ... Done` lines in the log.

## What each lever does and why it is needed

- `--series-s`: the Series S profile halves commit vs Series X (7.5 vs 14 GB)
- `VICTORY_STREAM_POOL_MB=1536`: engine streaming pool minimum (stock 3977 —
  impossible on this machine). Verified shrinks the pool reservation.
- `VICTORY_WORLD_DIST_SCALE=0.2`: world streaming radius x0.2, area x0.04.
  Sparse world — the price of survival.
- `VICTORY_WINDOW_KB=256`: shadow-memory window grid 4 MiB to 256 KiB.
  **The decisive lever.** Default windows waste half their memory (3.3 GB
  held vs 1.6 GB read, per Hydra's own measurements). The waste was pushing
  the WDDM shared-memory domain over its architectural budget (3615 MiB on
  8 GB RAM) — the actual death mechanism.
- `VICTORY_LATE_WAIT_LISTS=64`: fewer command lists in flight (default 256) —
  less upload memory + descriptor slots held at once.
- `VICTORY_WINDOWS_BAR_MB=0` + `VICTORY_SEND_BAR=0`: opt out of the
  BAR-inverting heuristic that misplaces memory on asymmetric hosts
  (BAR-INVERSION-FINDING.md).
- `VICTORY_WAIT_RESIDENT=textures`, texture budget/edge caps, low shadows,
  lowspec adaptive: shave texture memory costs.
- `VICTORY_LIBRARY_SAVE_MADE=50`: incremental library saves — pipelines
  survive even if the boot dies, so every boot makes the next one cheaper.
  Measured: library grew 5.2 to 64.6 MB across the first two surviving
  boots; loads replace compiles at ~49 ms vs seconds.

## The physics, honestly

Death mechanism on this hardware class: the world-activation spike demands
more GPU-attributed memory than the machine architecturally backs. WDDM
gives the GPU a shared-memory budget of roughly half of RAM (3615 MiB here);
the 2 GB card's own budget is 3403 MiB but half of that is demoted backing.
Default configuration crosses both budgets simultaneously at streaming
minute 7-9. The formula above keeps the shared domain ~900 MiB under budget
through the spike — survival through paging rather than refusal.

The price is thrash: total demand still exceeds physical RAM, so everything
pages. fps in-world is ~1 and recovers slowly. This is a proof of concept,
not a playable experience. What would make it genuinely playable: 16 GB RAM
(doubles the shared budget AND the backing) or a 4+ GB card (kills the
demotion pressure) — the same configuration then has massive headroom.

## For maintainers

Portable recommendations that fell out of this work:
1. Low-memory auto-profile: on ≤8 GB machines, window grid 256 KiB +
   bounded lists + stream pool minimum should be one switch, not twelve.
2. Warn when shell-set VICTORY_* vars are purged by the launcher.
3. Default VICTORY_WARM_SHARED=1 when preload --used is passed.
4. A third memory watermark on DXGI budgets — driver-internal consumption
   is invisible to physical/commit floors; deaths happen with hundreds of
   MB apparently free.

## Addendum: convergence measured (boot-13)

Second survival with identical config but warm library. Measured gains:
pipelines loaded=900 vs made=223, **zero** compile refusals (vs 155 cold),
frame-time recovery 4x faster. The first boot on a machine is expensive;
every later one is cheaper. Do not delete `%LOCALAPPDATA%\victory\cache`.

## Hardware-capability ceilings independent of memory (Pascal/GTX 10xx)

Some pipelines are refused for missing device features — `barycentrics`
(E_INVALIDARG refusals) and the mesh-shader pipeline. No software
configuration fixes these; content using them will never render on GTX
10xx. Observed consequence in-world: vegetation and props draw, but
terrain-level geometry may be absent (also consistent with the 0.2 world
scale — the two causes are not yet separated). Turing+ (GTX 16xx/RTX)
clears this ceiling.
