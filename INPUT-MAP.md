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
