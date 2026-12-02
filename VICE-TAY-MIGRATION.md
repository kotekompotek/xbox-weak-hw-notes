# Migrating the weak-hardware effort to the Vice-Tay lineage

2026-12-02. Decided by measurement, not preference.

## The control experiment

Same machine (i5-8300H, GTX 1050 2 GB, 8 GB RAM, Win10 19045), same game
files, same driver, two lineages booted within an hour of each other:

| | psox (VIctory lineage) | Vice-Tay (TaynanGT continuation) |
| --- | --- | --- |
| pipeline refusals | 244 deterministic | **0** (`refused_attempts=0`) |
| account-picker fps | 24-28 | **88-89** |
| UI text in menus | missing (invisible rows) | fully rendered |
| memory fit for 8 GB | hand-built eviction | automatic small-memory profile |
| compile scheduling | naive parallel | memory-aware, learns per-shader cost |
| input | keyboard-as-pad only | native keyboard+mouse plus pads |
| telemetry | log scraping | in-game overlay (fps/CPU/GPU/VRAM) |
| extras | — | preload/warm shader precompiles, FSR/DLSS fetchers, measured playtests |

The refusal verdict is important on its own: weeks of shader-model and
capability theorizing (SM 6.5/6.6/6.8, wave ops, int64, binding tiers — every
one measured and exonerated) ended the moment a second implementation created
every single pipeline on identical hardware. The refusals were never the
GPU. When a capability theory survives a week, build the control before
theorizing further.

## What Vice-Tay itself says about this machine

`vice-tay config` on 8 GB: the 8 GB small-memory profile activates on its
own, caches sized to the Windows share; and a blunt line — Series X commits
about 48 GB while it runs and this PC can give 35, so it is 13 GB short:
**play Series S**. The Series S build is a separate workspace
(`series-s/` in the repo), itself a continuation of the VIctory line with a
borderless full screen. Building it is the next step for this machine.

## What transfers from the psox effort regardless

- Agility SDK deployment mechanics (1.620.2 beside the exe, export version
  must match the dll — but note Vice-Tay fetches and wires it automatically).
- The toolchain trap (cargo/rustc PATH ordering) applies to any Rust build
  on this machine, Vice-Tay's included.
- Physical-memory-pressure eviction watermarks — XCL coordination continues
  to be the home for that measurement stream.
- Input injection knowledge (GetAsyncKeyState, hold longer than a frame).

## Open items specific to weak hardware on Vice-Tay

- Series X can boot here but memory will not survive world load; measure how
  far it gets anyway (data for the notes).
- Series S build + first boot is the sanctioned path.
- Mesh shader tier is 0 on Pascal; the docs say mesh shaders are used "for
  the world" — how the game degrades without them decides whether Pascal can
  ever render the world. Series S (RDNA2 feature profile targeting weaker
  hardware) may lean on them less; measure.
- `vice-tay preload` ahead of gameplay: shader translation once, offline,
  instead of in-game compile stalls on a 4-core CPU.

## Evening addendum: how far the Series X boot actually got

vt-boot1 (the same evening, ~40 minutes of runtime): the entire first-run
wizard cleared by injected input — account picker, navigation-type,
brightness calibration, warnings, privacy/terms checkboxes — and the game
continued into **its opening credits** (the neon "Director of Development
PHIL HOOKER" card rendering correctly, GPU 72% busy). Screenshots in
`screenshots/`.

The binding constraint is memory, exactly as `vice-tay config` predicts:
commit climbed past 13 GB with only hundreds of MB of RAM free, frame times
stretched to 20-35 seconds while the world streams and shaders compile in
process, VRAM sat over budget at 3.5/3.3 GiB. Notably the stall is a
**compile storm**, not refusals: `draws dropped for pipelines not made yet
frame=159337 draws=551 pipelines=313` — the world asked for hundreds of
pipelines at once and they were still compiling. `vice-tay preload` (offline
translation of every shader ahead of the run) is the designed answer and is
the first thing to run before any further gameplay attempt. Mesh shaders:
exactly one pipeline refused for lack of mesh tier across the whole boot —
Pascal's missing mesh tier is not the wall it was feared to be.
