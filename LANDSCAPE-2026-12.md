# Port landscape as of 2026-12-03 — DMCA wave and the convergence fork

## What died

- **TaynanGT/Vice-Tay**: DMCA-blocked by Take-Two on 2026-12-01
  (github.com/github/dmca 2026-12-01-take-two.md). The README's issue link is
  dead; the `TaynanGT--Vice-Tay` mirror that survived a day is gone too (404
  by 2026-12-03). Lesson validated again: clone early, keep local archives —
  our full copy sits at `D:\6PORT\vicetay` with all docs and history.
- VIctory upstream: dead earlier, same wave.

## What lives

- **ToLIManl/VIctory-Hydra** — a convergence fork merging cool_fox,
  Neptune_VI, fxceless, Vice-Tay and community PRs into one tree. Active
  (pushed 2026-12-02), live issue tracker, Series S supported natively in
  the same binary (`-SeriesS`, 720p scene), a memguard memory-pressure
  system with physical + commit floors, and a fix for the black-screen
  compile deadlock (#31: memguard's synthetic E_OUTOFMEMORY killed the
  screen-composite pipeline on 32 GB PCs with small initial pagefiles).
  This is the contribution target now: it is the only lineage with both
  active development and a place to send measurements.
- **xcl-dev/xcl** — the other survivor; memory-work coordination in #2639
  continues (Razormontana measuring detile allocations per our exchange).

## Reading for weak hardware

- Hydra README confirms the mesh-shader position: "parts of the world drawn
  with mesh shaders" need D3D12_OPTIONS7; GTX 10 series lacks it even with
  Agility. Parts, not all — consistent with the single mesh refusal seen in
  a full boot to the opening credits.
- Hydra measures 15-17 fps in-room on Series S 720p→1080p DLSS on their
  test hardware ( unspecified card, likely RTX class).
- Their memguard design independently converged on the dual-watermark
  scheme we recommended in xcl#2639: a free-physical floor for throttle and
  a commit floor for refusal. Our weak-host measurements are directly
  relevant to validating whether the floors are sized right for 8 GB
  machines — their #31 was a 32 GB machine, nothing below 16 GB is
  measured in either project.
