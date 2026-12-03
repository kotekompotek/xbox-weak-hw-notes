# boot-12: first survival past the world-loading wall

2026-12-03, the first boot in thirteen attempts to survive past streaming
minute 9 on 8 GB RAM + GTX 1050 2 GB. Alive at minute 20+ and counting.

## Configuration (the first with verified-delivered knobs, see ENV-PURGE-TRAP)

```
victory play --series-s --res 1080to1440 --fps 30 \
  --set VICTORY_STREAM_POOL_MB=1536 \      # engine streaming pool 3977 -> 1536
  --set VICTORY_WORLD_DIST_SCALE=0.2 \     # world LOD distance x0.2 (area x0.04)
  --set VICTORY_LOW_SHADOWS=1 \
  --set VICTORY_TEXTURE_EDGE_MAX=1024 \
  --set VICTORY_TEXTURE_BUDGET_MB=1200 \
  --set VICTORY_LOWSPEC_ADAPTIVE=1 \
  --set VICTORY_WINDOWS_BAR_MB=0 \
  --set VICTORY_SEND_BAR=0 \
  --set VICTORY_WAIT_RESIDENT=textures \
  --set VICTORY_LIBRARY_SAVE_MADE=50 \
  --set VICTORY_WINDOW_KB=256 \            # shadow-memory window grid 4 MiB -> 256 KiB
  --set VICTORY_LATE_WAIT_LISTS=64         # lists in flight 256 -> 64
```

Engine patches verified applied in-log (`engine ... Done` lines), stream-pool
reservation verified shrunk in procmem (largest mapped region 3977 -> 1536 MB).

## Telemetry through the spike

| | boots 4-11 (death) | boot-12 (survival) |
|---|---|---|
| card at spike end | 3096-3154 / 3403 | 3532 / 3403 (over budget, eviction) |
| shared at spike end | 3727-3745 / 3615 | 2795 / 3615 |
| outcome | E_OUTOFMEMORY, death | allocations succeed through paging |
| free physical | 96-670 MB | ~467 MB |

The same activation spike happened (card 2297 -> 3532) but the shared domain
stayed 900 MB under budget instead of crossing it, so the GPU memory manager
demoted/paged instead of refusing.

## Cost

Heavy thrash: 4.9-6.8 s/frame during the worst of loading (fps 0.15-0.2),
frames advancing (16100+), 80-4367 draws/frame. Not playable — but alive,
which no prior configuration achieved. Whether fps recovers once loading
completes is the open question at write time.

## Attribution analysis

boot-11 (engine patches, no window/list knobs): died as usual.
boot-12 (engine patches + window/list knobs): survives.

The decisive additions are VICTORY_WINDOW_KB=256 and/or VICTORY_LATE_WAIT_LISTS=64.
The window-grid mechanism is documented in Hydra's own source: 4 MiB windows
held 3.3 GB where 1.6 GB was ever read (run 60). On a RAM-starved host the
finer grid recovers physical backing that the WDDM shared-memory domain needs
to stay under its architectural budget (3615 MiB at 8 GB RAM). A controlled
separation (window-only vs lists-only) has not run yet; the window mechanism
has the larger documented effect.

## What this proves and does not prove

Proven: the survival threshold is crossable on 8 GB + 2 GB with software
configuration alone — the wall is soft, not hard, when memory waste is
eliminated.
Not proven: playable frame rate, world visibility (screen mostly black during
the thrash, draws in progress), long-term stability, loading completion time.

## Update: world rendering confirmed visually

~40 minutes into boot-12: the opening scene draws — sunset sky, ocean
horizon, coastal vegetation silhouettes (sparse: WORLD_DIST_SCALE=0.2 means
4% area), atmospheric haze, 284-2149 draws/frame. See
boot12-world-rendering.png. Frame time recovering: 6.8 s at the worst of the
spike, 1.4 s, then ~0.85 s within half an hour — the thrash is subsiding as
loading completes. fps oscillates 0.2-1.2 depending on frame content.

The iterative-convergence loop is proven in the same boot: the pipeline
library grew 5.2 to 33.7 MB capturing 370 streaming pipelines no boot ever
survived long enough to save before. A boot-13 would start warmer still.

## Final significance chain

1. 8 GB RAM + 2 GB VRAM was measured insufficient — nine boots, every death
   at the same minute (when all knobs were inert anyway, see ENV-PURGE-TRAP).
2. The wall was precisely located: WDDM shared-memory budget 3615 MiB on
   8 GB, crossed by the world-activation spike.
3. Software configuration — no hardware change — keeps the shared domain
   ~900 MiB under budget through the spike: the machine survives.
4. The world renders. At ~1 fps it is a proof, not gameplay — but every
   remaining problem (thrash, compile-under-pressure refusals, convergence
   warmth, input) is a tuning target, not a wall.
