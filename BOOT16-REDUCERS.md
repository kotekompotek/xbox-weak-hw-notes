# boot-16: content reducers — survival and fps records

boot-13 formula plus foliage-tier 0, iteration-tier 0, RT-pool-low,
shadow-cascades 1 (all engine patches verified `Done`).

| metric | boot-13 | boot-15 | boot-16 |
|---|---|---|---|
| world-entry fps | 0.2-0.4 | ~0.8 | **2.8** |
| in-world fps peak | 3.2 | 2.7 | **4.5** |
| in-world survival | ~8 min | ~16 min | **19+ min, alive at write time** |
| compile refusals | 0 | 0 | 0 |

Commit plateaus at ~12.1-12.3 GB rather than growing to failure; shared
domain stays ~1100 MB under its budget. The device-hang lifetime scales
with every reduction of memory-pressure event rate — library warmth first
(boot-15), then engine content volume reducers (boot-16). The model is now
predictive, not just descriptive: it said reducers would buy time, and they
did. Cost: visibly sparser world — diagnostic configuration, not a gameplay
recommendation.
