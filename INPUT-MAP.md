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
