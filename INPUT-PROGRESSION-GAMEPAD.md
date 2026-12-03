# Input progression: the keyboard is a stand-in gamepad, and the game answers it

Measured on a GTX 1050 / 8 GB PC, victory lineage boot-28 (2026-12-02).

## The trap

GTA VI's first interactive screen is not a keyboard menu. It is the Xbox
**account picker**: dark screen, bottom-right prompt
`ВЫБОР УЧЕТНОЙ ЗАПИСИ (Y)  PLAYER (A)` — gamepad buttons, not keys. Pressing
Enter on the keyboard *seems* to do nothing, and the dark screen with its 14
draws/frame looks exactly like a hang or a shader-starvation deadlock. Both
guesses are wrong: the game is simply waiting for a gamepad `A`.

## What carries input

`victory-hle`'s `gameinput.dll` module exposes host XInput pads on slots 0-3;
while none is connected, **the keyboard drives one stand-in gamepad**
(`FALLBACK_BUTTONS`): Enter=A, Backspace=B, X=X, Y=Y, arrows=dpad,
Q/E=bumpers, Tab=View, Esc=Menu, WASD=left stick, IJKL=right stick,
Z/C=triggers. The emulation reads `GetAsyncKeyState`, so injected
`keybd_event` input works without window focus — but a press must span at
least one frame (the game polls per frame; at 17-28 fps hold a key 0.5 s+,
do not tap).

## Evidence of progression

- Account picker: 14 draws/frame, dark blue, only the button prompt renders.
- After held Enter (A) and Y: draws drop to 4/frame and the screen becomes
  the full-color Vice City loading artwork — the travel-poster mural renders
  completely (flamingos, statues, foliage), 17 fps at 59 ms/frame on the
  GTX 1050.
- The menu's missing list items are not a hang: UI text/list rendering is
  partial because some graphics pipelines refuse to build on this GPU (see
  SM66-PIPELINE-REFUSALS), but the splash/prompt path uses shaders that do
  build — which is why prompts render while list rows do not.

## Practical script

```python
import ctypes, time
u32 = ctypes.windll.user32
def hold(vk, secs=1.2):
    u32.keybd_event(vk, 0, 0, 0); time.sleep(secs)
    u32.keybd_event(vk, 0, 2, 0)
hold(0x0D)   # Enter = gamepad A
hold(ord('Y'))
```

Do not bother with `SetForegroundWindow` or window messages: input is global
async-key state. Do not tap keys faster than a frame.

## v2.1 addendum (boot-17, 2026-12-03): checkbox widgets and input flakiness

- The legal-terms wizard checkboxes do NOT toggle with A (Enter). **dpad-right
  (right arrow) toggles checkbox state** — observed working, though
  intermittent.
- Input delivery is unreliable in long chained sequences: presses are dropped
  or doubled, so blind multi-step scripts desynchronize (a right meant for
  box2 can uncheck box1). Causes unidentified; possibly frame-timing edges.
- Background automation that spams keys interferes with manual sequences —
  kill input loops before scripted menu navigation.
- The v2.1 first-run flow reaches the legal wizard directly on a fresh
  profile; a pre-existing autosave instead lands in a save-load error menu
  ("Не удалось загрузить игру") which is gamepad-prompt driven.
- Mouse clicks do not reach the wizard (native mouse is for the F1 menu
  only, not title input).
- Brute-force approach: with boundary-idempotent arrow spam + toggle/confirm
  cycles, the wizard is an absorbing-state random walk — it completes
  eventually without supervision. Script: wizard-bruteforce.ps1.

## boot-17 empirical matrix (wizard checkboxes — all FAILED via keybd_event)

| method | result |
|---|---|
| Enter/A short (600-800ms) | no toggle |
| Enter/A long (2500ms) | no toggle |
| dpad-right (single, verified position) | no toggle in 20+ attempts; ONE unexplained success early |
| mouse click at checkbox coords | nothing (native mouse is F1-menu only) |
| brute-force 12 cycles up×4/right/down/right/down/enter | zero net progress |
| right-stick scroll then right | no toggle |

Navigation (arrows) and menu selection movement work reliably — input
reaches the game. Checkbox activation specifically does not. Open
hypotheses: (a) keybd_event-injected input is filtered for activation-type
events; (b) gamepad-device enumeration anomaly in v2.1 (kind=0x10 callback
with devices=0 eight seconds into boot); (c) an unknown game-logic gate.
Resolution path: physical keyboard test — if physical input toggles,
the injection path is at fault; if not, it is a translation-layer defect.

## ROOT CAUSE FOUND (boot-17→18): v2.1 raw-input keyboard path vs injection

v2.1 reads keyboard through **Raw Input** (RIDEV_INPUTSINK on a message-only
window, `gameinput.rs` `Keyboard::held`). Key facts:

- `VICTORY_RAW_KEYS=0` disables the raw path and falls back to the old
  `GetAsyncKeyState` polling (`all_down()` at every poll) — the exact path
  injected `keybd_event` input was documented to work through.
- The raw path is gated on `focused` and merges raw events with periodic
  full-sync polls; the interaction with injected input is intermittent:
  navigation presses partially land (some reach via full-sync correction),
  activation timing gets lost.
- System-level probe confirms injection is healthy: `keybd_event` down/up
  is visible in `GetAsyncKeyState` exactly as physical input. The loss is
  inside the raw-input merge logic, not Windows input delivery.
- Additional v2.1 evidence: "prompts gamepad pictures: CONTROLS is not
  KEYBOARD" — the wizard shows gamepad prompts, so checkbox activation
  expects the fallback-pad buttons whose state builds from the raw keys.

boot-18 tests `--set VICTORY_RAW_KEYS=0`. If wizard input becomes reliable,
this confirms a v2.1 regression report: raw-keys default breaks
injected/input-emulation scenarios (also relevant for Steam Input,
remote desktop, macro tools — anything non-physical).

## CONFIRMED (boot-18): VICTORY_RAW_KEYS=0 fully restores injected input

With `--set VICTORY_RAW_KEYS=0` the very first injected A press advanced the
account picker, and the legal-wizard checkboxes toggled with single A presses
(Enter) on the highlighted row — the wizard was completed in under a minute
after boot-17 spent hours stuck. Activation is plain A; no scroll-gate, no
dpad-right. The v2.1 default raw-input keyboard path breaks non-physical
input delivery (keybd_event/SendInput injection, presumably also macro
tools/remote input): navigation partially lands through the full-sync
correction path but activation timing is lost, making menus effectively
impossible to drive. Workaround is complete; upstream regression report
filed in Hydra issue #36.

Wizard sequence (RAW_KEYS=0): A/Enter toggles the highlighted checkbox;
dpad up/down move rows; Подтвердить activates once both boxes are checked.

## Focus-stealing root cause + automation primitives (boot-19/20 findings)

1. **Focus theft is the remaining input-flakiness cause**: Windows popups
   (Store promos, notifications, IDE windows) steal foreground from the game
   window. Hydra's input path gates on focus in BOTH modes
   (`if !focused { return Vec::new() }` in `Keyboard::held`), so input dies
   whenever the game is not the foreground window. Mitigation: focusguard.ps1
   watchdog re-foregrounds the victory window every 5 s.
2. **Letter keys scan-code path**: polling mode synthesizes scan codes via
   `MapVirtualKeyW(MAPVK_VK_TO_VSC_EX)`, so letters should work — but the
   exact conditions need verification. Non-letter keys (Enter, arrows, Esc)
   are proven reliable.
3. **`VICTORY_INPUT_REPLAY=<file>` / `VICTORY_INPUT_RECORD=<file>`**: built-in
   pad-tape automation. Line format: `ms slot buttons lt rt lx ly rx ry` all
   hex (float bits); `wait` holds until `<file>.go` exists. Button bits:
   A=4 B=8 X=0x10 Y=0x20 MENU=1 VIEW=2 UP=0x40 DOWN=0x80 LEFT=0x100
   RIGHT=0x200 LB=0x400 RB=0x800 L3=0x1000 R3=0x2000. ly=+1.0 (3f800000) is
   stick-up (W). This bypasses keyboard injection entirely — the designed
   path for unattended boots and gameplay-input tests.
4. **Memory-crash hypothesis (boot-18)**: the title queried system memory
   status right before its crash. Knob `VICTORY_TITLE_MEMORY_LIMIT_MB`
   (min 2048) overrides the reported console memory budget — candidate for
   reducing crash-under-pressure by making the game stream more
   conservatively. Untested; boot-21 candidate.
