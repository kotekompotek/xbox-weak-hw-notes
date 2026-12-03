# boot-13: the convergence loop pays off — measured

Same configuration as boot-12, the only difference: a warm 64.6 MB pipeline
library built by the boots before it. Result: survival reproduced (second
crossing of the minute-7-9 wall), and every quality metric improved.

| metric | boot-12 (cold) | boot-13 (warm) |
|---|---|---|
| pipeline library at start | 5.2 MB | 64.6 MB |
| pipelines loaded vs made | loaded=129 | **loaded=900, made=223** |
| shader-compile refusals (E_OUTOFMEMORY) | 155 | **0** |
| frame-time recovery | 6.8→0.85 s over 20+ min | 704→389 ms in 25 s |
| survival | first ever | reproduced |

The compile-under-memory-pressure failure mode — the cause of missing
objects in the boot-12 world — is entirely eliminated once the pipelines
are already in the library. The translation layer never has to compile
under thrash, so nothing is refused, so the world geometry that was missing
in boot-12 has its shaders from frame one.

The iterative-convergence prediction is now confirmed: each boot invests in
the next. Library size across the arc: 5.2 → 33.7 → 64.6 → 76.8 MB.
`VICTORY_LIBRARY_SAVE_MADE=50` is essential — default save cadence would
have lost most of this.

Visual state: opening scene rendering at 632 draws/frame, fps recovering
through 2.6 and climbing. Vegetation renders over the coastal terrain;
sparse because WORLD_DIST_SCALE=0.2.

## Final outcome: steady-state device hang (new death mode)

boot-13 ran in-world ~7-9 minutes at ~3 fps, then the device hung — distinct
from the loading wall. Commit had grown 7.6→12.1 GB during in-world
streaming; shared domain still under budget; no allocation failure logged —
the GPU simply stopped responding under sustained paging. Three-stage arc:
loading wall (crossed by config) → compile refusals (crossed by convergence)
→ steady-state device hang (the remaining frontier, fundamentally physical).
