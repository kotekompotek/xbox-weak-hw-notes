# The 2 GB VRAM death cascade — fully instrumented (VIctory-Hydra boot-2)

Reproduced twice in Hydra Series S mode (boot-1: minute 14, boot-2: minute 12),
same wall as psox boot-24. The cascade in order:

```
memory now: committed 7514 MB, the card's own 2289 MB in use of a budget of 3403 MB
   ... streaming continues, card memory climbs ...
card's own 3084 MB in use                                    ← 91% of budget
WARN pipeline::refused: host pipeline failed key=5bb23d33… stage="compute"
     hr=0x8007000e lacks=""                                  ← E_OUTOFMEMORY, no feature lacks!
WARN pipeline::refused: host pipeline failed key=d240837d… stage="root signature"
                                                           ← even root signatures fail now
ERROR host GPU device removed … (0x887A0007)                 ← device reset, process dies
```

## The key insight: driver memory is invisible to user-mode accounting

At death: process working set 1.5 GB, commit 7.5 GB of a 40 GB limit — the
process looks healthy by every user-mode measure. Yet the driver is out of
memory: VRAM exhaustion plus kernel-side driver allocations do not appear in
any per-process commit/working-set counter. Hydra's memguard watches exactly
those user-mode counters (free physical, free commit) — correctly for the
failure class it was designed for (32 GB hosts with small pagefiles), but it
cannot see this one.

The only user-mode-visible proxy: DXGI's `QueryVideoMemoryInfo` budget figures
(`card's own in use` / `budget`). Hydra logs them every 5 s and evicts against
them (`sweep: host copies let go under pressure` fired repeatedly in the final
minutes). Eviction lost the race against streaming demand: a Series S world
simply wants more than 2 GB of resident texture/buffer memory.

## Implications for watermark design (feeds xcl#2639 discussion)

Three independent memory domains, each with its own failure mode:

1. **Commit** — process allocation failure (memguard's commit floor: correct)
2. **Physical RAM** — thrashing death-by-paging (physical floor as throttle: correct)
3. **Driver/GPU memory** — device removal (NOT covered by either; needs the
   DXGI budget as a third watermark, with pipeline creation throttled when
   `in use / budget` crosses a high water mark)

A port that wants to survive 2-4 GB cards needs all three.

## What zero-cost evidence says about headroom

Series S mode already halves commit vs Series X (7.5 vs 14 GB). VRAM pressure
is content-driven (world textures sized by the game, not the output
resolution), so resolution knobs cannot fix it. Texture eviction is already
active; what is missing is admission control on the compile/stream-in side
when the card budget is nearly exhausted — pipelines kept compiling (4-5 s
each) and textures kept streaming right into the wall.
