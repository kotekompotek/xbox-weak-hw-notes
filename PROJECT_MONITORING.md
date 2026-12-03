
## 2026-12-03 boot-13 convergence MEASURED + second survival

Survival reproduced (not a fluke). Warm library loaded=900 made=223, ZERO compile refusals vs 155 cold, frame recovery 4x faster (389ms in 25s vs 20+min). Library 76.8MB now. Intro cutscene playing in-world (camera on rails moving). Pascal ceilings documented: barycentrics + mesh pipeline refusals — terrain may never render on GTX 10xx regardless of memory. Input test inconclusive (cutscene not player-controlled). boot13-outcome.txt recorder live. Published: issue #36 comment 7363611717, BOOT13-CONVERGENCE.md.

NEXT SESSION: read boot13-outcome.txt for final fate; check Hydra #36 replies; consider gameplay-input verification if cutscene completes; possible ablation science (window_kb alone vs stream pool alone) now that survival is reproducible.

## 2026-12-03 late — INPUT REGRESSION CRACKED: VICTORY_RAW_KEYS=0

**Breakthrough of the session**: the v2.1 first-run wizard blocker is solved.
v2.1's new raw-input keyboard path (RIDEV_INPUTSINK sink + merge logic in
`gameinput.rs`) drops non-physical input timing — navigation partially lands
via full-sync correction but activation never does, so menus are undrivable
by injection. `--set VICTORY_RAW_KEYS=0` restores the polling path and input
works perfectly: first A press advanced account picker, checkboxes toggled
with single A presses, legal wizard completed in under a minute. Wizard
activation is plain A/Enter on the highlighted row — no scroll-gate, no
dpad-right. Published: Hydra issue #36 comment 7366981310.

boot-18 state at session end: wizard passed, game in black-screen transition
toward story mode, memory telemetry live (committed 7578 MB, card 2088 MB in
use at menu phase). boot-18 launch config (the proven formula + input fix):
`--set VICTORY_RAW_KEYS=0 VICTORY_STREAM_POOL_MB=1536 VICTORY_WORLD_DIST_SCALE=0.2 VICTORY_WINDOW_KB=256 VICTORY_LATE_WAIT_LISTS=64 --series-s --res 1080to1440 --fps 30`.

NEXT SESSION PRIORITIES:
1. Check boot-18 outcome: did it reach streaming/in-world? First ever boot
   with working input + v2.1 memory architecture — the key measurement.
2. v2.1 shared-domain comparison vs v2.0 in-world (promised upstream).
3. In-game input verification now possible (W/Escape attribution).
4. If in-world: measure steady-state device-hang timing under v2.1.

## boot-18 outcome (v2.1 + working input) — first in-world v2.1 measurement

- Reached IN-WORLD rendering (city skyline, vegetation, night lights) — first
  v2.1 boot to enter the world on this rig.
- fps recovery best ever: 1.7 fps at entry → **3.9 fps within minutes**
  (v2.0 boots needed 20+ min for similar).
- Memory: committed ~11.7-12.0 GB, card 3493-3574/3403 (eviction active),
  shared 2209-2725 MB — shared slightly lower than v2.0 at same phase.
- ZERO E_OUTOFMEMORY compile refusals (warm library + v2.1).
- Death: title crash (Breakpad) ~10 min in-world, not device hang — the same
  crash-under-pressure mode as boot-14. Input was never tested in-world
  (cutscene phase throughout).

## 2026-12-03 late — streaming watchdog root-caused; keys-file input channel

- **The deterministic in-world death is the title's own streaming-progress
  watchdog** (STREAMING-WATCHDOG.md): zero resident streaming slots while the
  world loader pumps → deliberate int3 at +0x2279daa. Same address in boots
  14/18/20, config-independent. Content reducers cannot help (cinematic's
  mandatory streaming set). Published upstream: comments 7368370717 (watchdog),
  7368632559 (input layout).
- **Letters die on non-US layouts**: scan-code synthesis via MapVirtualKeyW is
  layout-dependent; pad_key requires the US scan position. Russian layout →
  X/W/A/S/D all dead in injection AND physical input (polling mode).
- **VICTORY_KEYS_FILE is the correct input channel** — live file-append keys,
  focus/layout immune. NOTE: backslashes in the `--set` path get eaten by bash
  unquoted — use forward slashes or single quotes: `--set 'VICTORY_KEYS_FILE=D:/6PORT/keys.txt'`.
- boot-22 in flight: VICTORY_TITLE_MEMORY_LIMIT_MB=12288 experiment (bigger
  Level-3 pools vs watchdog). Wizard passed via injection again (Enter+arrows
  reliable; letters impossible on this machine without keys-file).
