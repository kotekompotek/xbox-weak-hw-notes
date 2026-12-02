# Memory-management architectures for small-VRAM hosts: DXVK vs the VIctory lineage

Notes from reading both codebases while measuring GTA VI boot deaths on a
2 GB card. Written for the small-memory design discussion (VIctory-Hydra #36,
xcl-dev/xcl#2639).

## DXVK (mature, battle-tested on exactly this hardware class)

From `dxvk_memory.cpp` / allocation mode handling:

- **Allocation modes as first-class citizens**: every allocation carries a mode
  (e.g. `NoDeviceMemory`). Eviction weight is mode-dependent — allocations that
  don't need device memory are evicted with a 16x size overestimation, so they
  leave first and the count of eviction *operations* per request stays low
  (anti-stutter).
- **Priority ordering of memory operations**: eviction and residency requests
  outrank defragmentation so defrag can't starve the pressure response.
- **Pool balancing**: resource pools steal from the largest pool under cache
  pressure — self-balancing without central tuning.
- **LRU eviction with admission awareness** — eviction decisions happen at
  allocation time, before the driver is asked.

## VIctory-Hydra (observed in boots on 2 GB VRAM)

- Staging-copy architecture: every texture has a system-memory staging buffer
  (detiled once) plus a card copy; both are evictable (`let_go_staging`,
  slot-pressure sweeps). Without pressure the staging cache alone reached
  2.1 GB in one run — eviction is essential, not optional.
- Eviction exists and fires (we watched it sweep in the final minutes of every
  boot) — but it is a *reaction*. What is missing is DXVK-style *admission*:
  new textures and driver compiles are admitted without consulting the budget
  until pressure is already critical. On a 2 GB card the margin between
  "pressure detected" and "driver out of memory" is a few hundred MB — not
  enough time for reactive eviction to catch up when stream-in is fast.
- The watermark inputs are user-mode memory counters (physical, commit), which
  do not cover driver/kernel memory at all; DXGI `QueryVideoMemoryInfo` is
  logged but not used as an admission input.

## The portable design pattern

Three layers, in order of increasing cost:
1. **Admission control** at allocation/compile time, keyed to the DXGI budget
   ratio — cheapest, prevents most deaths (DXVK does this at allocation time)
2. **Mode-weighted eviction** — evict what costs least to restore first
   (staging copies are cheap to rebuild; do driver-compile results count as
   cheap? they're in the driver's on-disk cache, so yes)
3. **Reactive sweeping** as the backstop — already present in both

## Relevance beyond GTA VI

Any translation layer targeting big-streaming games on the 2-4 GB card class
(DXVK on old laptops, VKD3D on handhelds, Xbox layers here) hits the same
wall. The DXGI-budget-admission pattern is the portable piece.
