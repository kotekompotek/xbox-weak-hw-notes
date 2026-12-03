# boot-14: world-scale ablation — content reduction proven NECESSARY

Intended as a 0.1-scale test, but VICTORY_WORLD_DIST_SCALE rejects values
below 0.20 — so boot-14 accidentally ran the perfect ablation: stock world
scale (1.0) with every other survival knob active (window_kb 256, stream
pool 1536, late_wait_lists 64, warm 76.8 MB library, BAR optout, texture caps).

Result: **death in the loading zone, minute ~8 of streaming** — the wall
returned. Final frames 8.4 s/frame in deep thrash, then the title itself
crashed (its own Breakpad reporter fired; the 50 MB minidump upload was
blocked by the HLE net layer as designed). Not the device-hang mode of
boot-13 — the loading wall itself, back when content volume is uncapped.

Conclusion: BOTH mechanisms are necessary, neither sufficient alone:
- window grid / translation-layer waste elimination (boot-11 died without it)
- content volume reduction (boot-14 died without it)

The survival formula stands as documented in WEAK-HARDWARE-GUIDE.md.
