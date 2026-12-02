# VIctory-Hydra first boot on 8 GB RAM / GTX 1050 2 GB — measurements

Boot: 2026-12-03, `victory play --series-s`, Agility 1.614.1, hydra tree
ToLIManl/VIctory-Hydra @ 9dca565-ish (cloned 2026-12-03).

## Headline numbers vs the same screens on other lineages

| Screen | psox fork | Vice-Tay | VIctory-Hydra |
|---|---|---|---|
| Account selection | 24 fps | 89 fps | **139-144 fps** |
| Jason loading art | — | 44 fps | **132 fps** |
| Lucia loading art | — | 17 fps (Series X) | **85 fps** |
| Pipeline refusals | 244 unique | 0 (1 mesh) | **0** (1 mesh, logged once) |

First-run wizard did not reappear: the game data folder copied over from the
Vice-Tay data directory was accepted as-is (same lineage), which also confirms
save/config portability across the merged tree.

## Boot-time observations

- Built-in telemetry writes every 5 s: fps, ms/frame breakdown (preparing /
  copies / textures / GPU), texture admission and eviction counters, host-copy
  memory. No external instrumentation needed for most measurements.
- Memory-pressure line appears at frame 1 with exact figures:
  `physical_free_mib=1198 available_commit_mib=20088` — the residency system
  sees the small host correctly and limits prefetch/idle storage.
- Memguard did not produce synthetic refusals: zero refused pipelines, matching
  expectation (commit floor 4 GB vs ~20 GB free commit; physical floor is a
  throttle, not a refusal).
- One mesh-shader pipeline refused (Pascal has no mesh tier) — logged once,
  non-fatal, consistent with Vice-Tay.
- Working set during loading screens oscillated 1.1-1.7 GB; fps dips to 1-2
  during shader-compile bursts inside loading, recovering to 85-144.

## Open measurements (in progress)

- World streaming memory profile: does Series S 720p fit commit better than
  Vice-Tay's Series X (which peaked ~14 GB)?
- Deepest progression: credits / in-game.
- Compile-stall behaviour during first world entry.
