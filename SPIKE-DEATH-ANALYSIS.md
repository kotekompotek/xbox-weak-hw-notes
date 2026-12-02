# The loading-completion spike — the true final boss on 8 GB RAM

Replicated across boot-4 and boot-5 (VIctory-Hydra, Series S, different cache states):

```
T+0     card 2286/3403, shared  700 — plateau for minutes, fps stable 30
T+47s   card 3089/3403, shared 3753 — +800 MB VRAM, +3 GB shared
T+~80s  dead — device removed 0x887A0007, free physical RAM 96-99 MB
```

## Established facts

- The spike magnitude and timing are reproducible (minute 8-9 of world
  streaming), independent of shader-cache warmth. boot-5 with a fully converged
  warm cache survived 8.5 min vs boot-4's 8 min — compile elimination does NOT
  move the wall. The spike is the game's own demand, not a compile collision
  (compiles make it worse but are not the cause).
- The spike is a phase transition, not gradual streaming: consistent with the
  end-of-loading scene activation (full texture set + render targets + spawned
  world becoming resident at once).
- Physical RAM exhaustion is the final mechanism: free physical hits double
  digits in the last seconds. Commit (11.8/40 GB) and even VRAM (3089/3403)
  still show headroom at that point — neither watermark sees it coming in time.
- The GPU-removal reason text varies: one boot reported the driver blaming
  "some other application" — standard DXGI text, but a reminder that on an
  8 GB host EVERY process (desktop, browser, antivirus) competes for the same
  physical pages the driver needs.

## Implications

- Reactive eviction cannot work inside a 47-second window.
- The only viable paths: (a) shrink the spike itself — texture mip-capping
  (VICTORY_TEXTURE_EDGE_MAX) and texture budget caps, under test in boot-6;
  (b) spread it — nothing known controls the activation rate;
  (c) more physical RAM — the honest fix.
- For watermark design: physical-free *rate of change* is the leading
  indicator worth watching — the level looks fine until seconds before death,
  but the slope goes vertical almost a minute earlier.
