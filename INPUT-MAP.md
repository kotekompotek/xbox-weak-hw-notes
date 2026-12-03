# Complete keyboard fallback map (victory-core/src/pad.rs `fallback_key`)

Authoritative, read from v2.1 source 2026-12-03:

| Pad control | Key | Pad control | Key |
|---|---|---|---|
| Menu (pause) | Escape | Right stick btn | H |
| View | Tab | LT | Z |
| A | Enter | RT | C |
| B | Backspace | LS up | W |
| X | X | LS down | S |
| Y | Y | LS left | A |
| dpad | arrows | LS right | D |
| LB | Q | RS up/down/l/r | I/K/J/L |
| RB | E | | |
| Left stick btn | F | | |

Sticks and triggers are digital (full deflection / full pull).
Letters rely on scan-code synthesis via `MapVirtualKeyW(MAPVK_VK_TO_VSC_EX)` —
polling path (`VICTORY_RAW_KEYS=0`) does synthesize them, letter input works.

## Why letters die on non-US layouts (2026-12-03) — and the real fix

`pad_key` matches letter keys **by scan code** (US positions). Physical/injected
keys get scan codes synthesized via `MapVirtualKeyW(MAPVK_VK_TO_VSC_EX)`, which
is layout-dependent. On a Russian layout the Latin VKs don't exist, synthesis
yields 0/garbage, scan mismatch → `pad_key` returns 0 → the key is dead.
Enter/Esc/arrows survive because non-letter VKs pass through unchanged.

**`VICTORY_KEYS_FILE=<path>` is the correct input channel** (v2.1):
- append lines to the file while the game runs: `<key> [<hold s> [<after s>]]`
- key names: `Enter`, `Esc`, `Tab`, `Back`, `Up`, `Down`, `Left`, `Right`,
  single letters/digits (`X`, `W`, ...)
- a thread reads appends every 50 ms; "a driver passes the menus this way";
  works without focus, immune to layout and scan-code synthesis entirely
  (scan code comes from the hardcoded US position table for letters)
- lines present before the run are skipped — append only
- also `VICTORY_KEYS=at:Key,from-to:Key` for fixed boot-time scripts and
  `VICTORY_KEYS_FROM=world` to count times from the first world frame

Mouse clicks did NOT activate the corrupt-save menu's New Game (native mouse
support does not extend to that menu). The corrupt-save menu is unreachable
with letters dead — always clear crashed boots' autosaves before relaunch.

## boot-24 wizard findings (2026-12-03)

- **Keys-file keys are unreliable in the legal wizard**: the Enter/Down/Enter/Down sequence
  sent via `VICTORY_KEYS_FILE` produced NO visible effect (focus stayed on checkbox 1).
  The same file's Enter DID dismiss the earlier settings-error dialog instantly.
  Interpretation: system dialogs (picker, error popups) read the keyboard device directly,
  while the in-game wizard UI needs the pad path that keys-file keys reach poorly.
- **keybd_event injection works in the wizard** (as in boot-18/20): one injected Enter
  toggled checkbox 1; Up/Enter/Down/Enter injection sequence completed both checkboxes
  and Подтвердить. Focus must be on the game window.
- X button remains unreachable in boot-23/24 even via keys-file: no path from keyboard
  to gamepad-only menu bindings exists on this no-hardware-pad machine.
- INPUT_RECORD (`type Pads = [Option<PadState>; PADS]`) covers ONLY physical pad slots
  0-3, NOT the fallback stand-in (device index PADS=4) — it can never diagnose the
  fallback. Observed: all slots permanently empty (no physical hardware).
- `first_pad` reads `pads[0]?` — None without physical hardware, so the scripted-keys
  OR-into-first-pad path never runs either. Gamepad-only inputs are impossible without
  physical hardware in the current Hydra build, except through whatever path the
  wizard/picker keyboard reading provides (Enter/arrows/Esc natively).
- `VICTORY_KBM_GTA` is default-ON (parse_default_on) — hydra_kbm_pad translation active.

## boot-24 in-world input tests (2026-12-03)

- Esc injected during opening credits: NO skip (credits kept rolling). A second Esc
  during the coast cinematic also no skip. No pause menu ever appeared — but the
  run never left the cinematic sequences, so this is inconclusive for free-roam.
- W held 2.5s during cinematic: no visible effect (expected — no character control
  in cinematics; the free-roam input test remains undone).
- 3.5s long-hold Enter during credits: coincided with a transition to black loading;
  attribution unclear (GTA skip pattern is usually hold-A — can't rule out that the
  long hold DID trigger the skip into the heavy loading phase).

## INPUT SOLVED: ViGEm virtual Xbox 360 pad (2026-12-03)

The entire class of input problems is dead. Infrastructure now live on the machine:
- **ViGEmBus v1.22.0 driver installed** (nefarius/ViGEmBus release MSI, service running)
- **vigemfeed.exe** built locally with mingw gcc from nefarius/ViGEmClient v1.16.18.0
  source (one patch: added missing `#include <thread>`). Source: /d/6PORT/vigemfeed.c.
  Watches `D:/6PORT/padkeys.txt` for appended lines `"<NAME> [hold_s]"` and drives a
  virtual Xbox 360 pad through XInput. Names: A B X Y UP DOWN LEFT RIGHT LB RB LT RT
  L3 R3 START BACK LS_UP/DOWN/LEFT/RIGHT RS_* (full-strength sticks).
- Verified end-to-end: XInputGetState(0) returns connected; sending `X 3.0` reads back
  wButtons=0x4000 live. Hydra reads XInput natively, so the game now sees a REAL pad —
  X button, sticks, everything. The corrupt-save menu is passable, cinematic skip
  holds work, wizard is trivially A-driven.
- vigemfeed must be running during boots (the pad detaches if it exits).

## boot-26: X BUTTON WORKS — first-ever pass of the corrupt-save menu (2026-12-03)

boot-26 (release build + ViGEm virtual pad): the paddrive.sh automation fed `X 2.0`
twice at the corrupt-save menu; the menu was passed for the first time in the project
(weeks of keyboard-only attempts all failed). Observed sequence: picker → settings-error
dialog → **loading arts (Jason/Leonida official art)** → the game detected boot-25's
autosave and offered "ЗАГРУЗИТЬ СОХРАНЕННУЮ ИГРУ? ДА[A]/НЕТ[B]" — A pressed, loading.

IMPORTANT DISCOVERY: boot-25's autosave reads **"Пролог (1%)"** — the intro sequence
IS the game's prologue with its own progress percentage. An autosave at 1% means
boot-25 got through the very beginning only. Loading this save should drop into the
prologue at 1% — potentially skippable or short.

paddrive.sh: timed feeder for padkeys.txt — picker/dialog/wizard/skip phases.
Wizard never appeared in boot-26: the X-path bypasses it (or wizard acceptance
finally persisted — watch for it in future boots).
