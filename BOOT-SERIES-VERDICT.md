# Boot series verdict: seven controlled experiments on 8 GB RAM / GTX 1050 2 GB

All boots VIctory-Hydra @ 9dca565, Series S profile, same machine, same game path.
"Streaming survival" = time from world-streaming start to process death.

| boot | config | survival | death mode |
|---|---|---|---|
| 1 | defaults | ~14 min | device removed 0x887A0007 |
| 2 | defaults, warm cache | ~12 min | device removed |
| 3 | BAR opt-out | ~9 min | command-list E_OUTOFMEMORY (no device removal) |
| 4 | BAR opt-out + fps30 + 1080to1440 + WAIT_RESIDENT=textures | ~8 min | device removed in the spike |
| 5 | boot-4 config + converged warm cache | ~8.5 min | device removed in the spike |
| 6 | boot-5 config + TEXTURE_BUDGET_MB=1200 + EDGE_MAX=1024 + LOW_SHADOWS + LOWSPEC_ADAPTIVE | ~9 min | device removed in the spike |
| 7 | boot-6 config + max free RAM (3.5 GB) | (running) | — |

## Negative results that matter (each cost a controlled boot)

- **Shader-compile warmth does not extend survival.** Converged `preload --used`
  eliminated compile stalls almost entirely; survival moved 8 → 8.5 min (noise).
- **Texture mip-capping does not engage**: telemetry shows the layer already
  stores textures at viewed mip levels only (167 MB card-resident vs 2321 MB
  full-size across 2514 copies) — `EDGE_MAX` capped zero textures because none
  needed it. Texture memory is not the spike driver.
- **Memory placement knobs redistribute but don't create headroom** (BAR opt-out
  moved death from device-reset to system-side OOM but shortened nothing).
- **fps cap 30 does not spread the spike** — it arrives in the same wall-clock
  window regardless.

## Positive results

- The death is a **deterministic phase-transition spike** at the end of world
  loading: +800 MB VRAM and +3 GB shared within ~47 seconds, minute 8-9 of
  streaming, reproducible across five boots. Physical RAM collapses to double
  digits MB in the final seconds.
- Input injection requires the game window in FOREGROUND — the layer gates
  gamepad input on focus, like a console would. `keybd_event` works only then.
- The layer's texture-levels-viewed mechanism already does most of what
  texture-capping would.

## Open question boot-7 tests

Does ~1 GB of additional free physical RAM (3.5 vs 2.5 GB at boot) change the
outcome? If yes: the margin is thin and the machine is tantalizingly close —
modest hardware addition (8→16 GB RAM) or freeing more would flip it. If no:
the spike exceeds anything RAM management can provide at 8 GB total.
