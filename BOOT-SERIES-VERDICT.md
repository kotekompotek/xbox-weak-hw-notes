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

> **CORRECTION (2026-12-03 late, see ENV-PURGE-TRAP.md)**: every knob in boots 3-10 was silently stripped by victory play env purge — none reached the game. Negative knob results below are void as knob tests (valid as measurements of DEFAULT config). Config-independent findings stand. boot-11 is the first verified-delivery boot.

## boot-7 verdict: NO — RAM freeing does not flip it

boot-7 booted with ~3.5 GB free physical RAM (vs ~2.5 GB typical), all else
equal to boot-5/6. Death at 22:45:50, streaming minute ~7.5 — same window as
boot-4/5/6, same signature: command-list close `E_OUTOFMEMORY` after the spike.

The extra gigabyte of headroom did not extend survival measurably. Combined
with boot-3/4 compilemem data (free physical hits ~96-99 MB at death even from
higher starts), the spike demand at loading completion exceeds anything an
8 GB machine can provide — it consumes all available physical memory
regardless of starting headroom. The wall is fundamental to 8 GB total RAM,
not to background-process trimming.

## boot-8 (running at write time): content-reduction knobs

Last untested lever class: `VICTORY_LOD_SCALE=0.5` + `VICTORY_SMALL_CULL=1`
reduce scene geometric content rather than memory management. If the spike is
proportional to scene content, halving LOD detail might shrink it under the
machine's ceiling. Expectations low — textures already proven not the driver,
and geometry buffers are smaller than textures — but it is the final untested
content-side lever.

## Confirmed negative-results matrix (final)

| Lever | Result |
|---|---|
| BAR placement opt-out (boot-3+) | VRAM plateau achieved; death moved to shared/command-list domain |
| Preload / warm pipeline cache (boot-4/5) | Compile storms gone; death unchanged — spike is game demand |
| Texture budget + mip clamp + lowspec adaptive + low shadows (boot-6) | Trajectory identical — textures already mip-stored, not the driver |
| ~1 GB extra free RAM at boot (boot-7) | No survival extension — spike consumes all headroom |
| fps cap 30, Series S profile, 1080to1440 | Necessary for reaching streaming at all; not sufficient |

## What the series proves

1. GTA VI world loading on this software stack reaches a phase transition
   (~minute 7-9 of streaming, remarkably consistent) that demands more memory
   than 8 GB RAM + 2 GB VRAM + 32 GB pagefile can physically back in the time
   the engine allows.
2. No software configuration of the translation layer changes that — the
   levers above span memory placement, compile timing, texture geometry, and
   process headroom. All orthogonal. All negative.
3. The machine is not "close": boot-7 shows even +12% total RAM headroom
   changes nothing measurable.
4. What would work: 16 GB RAM (spike fits in physical memory, eviction pacing
   can spread the rest), or upstream spike-admission-control that defers
   content activation across frames — which changes game loading semantics
   and is a real engine-level project, not a knob.

The hardware verdict stands: 8 GB RAM is below the floor for GTA VI world
loading on any current port; the translation stack itself is proven innocent —
all its measurable overheads were controlled for and ruled out one by one.

## boot-8 verdict: LOD content reduction — negative

`VICTORY_LOD_SCALE=0.5` + `VICTORY_SMALL_CULL=1` on top of the full boot-6/7
set: identical memory trajectory (same 2350 MB card plateau), death at
streaming minute ~9-10 with the same command-list E_OUTOFMEMORY. Geometry
content is not the spike driver either — consistent with the texture-cap
result, since both asset classes were already shown small next to the spike's
multi-GB demand. Every content-side and memory-management lever class is now
exhausted: placement, compile warmth, textures, geometry, headroom.

## boot-9 (prepared): the clean-isolation experiment

Two findings from pipeline-library analysis motivate the final boot:
preload never wrote to the host pipeline library (VICTORY_WARM_SHARED
defaults off — only the driver cache was warmed), and the 180 s save cadence
means fatal-zone pipelines never persist across boots (VICTORY_LIBRARY_SAVE_MADE
defaults off). boot-9 fills the library properly, then boots with incremental
saves. Even if death comes at the same minute — expected, since the spike is
game asset demand — this isolates the game's own loading demand with zero
compile-thread interference, completing the control series, and establishes
the correct preload configuration for all weak-hardware users.

## boot-9 verdict: the definitive clean-room experiment — game/driver demand proven

Configuration: host pipeline library properly filled (`VICTORY_WARM_SHARED=1
preload --used`, library 3.69→5.2 MB, early-boot pipelines load at ~49 ms),
plus `VICTORY_LIBRARY_SAVE_MADE=50` incremental saves, plus the full boot-6
lever set.

Result: death at streaming minute ~8-9 — the same window — command-list
E_OUTOFMEMORY. But this time with the cleanest possible telemetry:

- **Zero compile activity during streaming**: 7 compiles total, all in early
  boot, all finished before streaming. Library hits absorbed everything.
  Compile interference is now formally, numerically ruled out.
- **Free physical RAM at death: 400-900 MB** — not the 96-99 MB collapse of
  boots 4/5. Death did NOT coincide with physical exhaustion this time.
- **Title's own memory flat at 3037 MB private** through the final minutes —
  the game side was not growing.
- **Host-side private memory (layer heap + stacks + the driver): 4344 MB**
  and creeping up (4330→4344 in the final minute) — the growth domain is the
  driver, not the game.

### Refined death model

The binding constraint is inside the GPU driver's memory management, invisible
to user-mode telemetry: with a 2 GB card (budget-reported 3403 MB but 2048 MB
physical), streamed content overflows VRAM into system-memory backing. The
driver's bookkeeping, demotion backing, and internal heaps grow monotonically
with streaming progress (measured: host-private 4.3+ GB at death) until the
driver refuses further GPU-memory commitment — E_OUTOFMEMORY at command-list
close — regardless of user-mode-visible free RAM.

This explains every observation in the series:
- invariant death minute across all configurations (demand scales with
  streaming progress, not with any knob),
- failure even with free physical RAM (the refusal is internal to GPU memory
  management, not the system allocator),
- why a 4 GB+ card would not hit it (no demotion pressure — VRAM holds the
  working set directly),
- why user-mode accounting always looked healthy (driver-internal memory is
  not fully visible in process private bytes, and even the part that is —
  host addresses — was mistaken for layer overhead).

### Final control matrix — every hypothesis ruled out numerically

| Hypothesis | Ruled out by |
|---|---|
| Shader model / feature caps | lacks="" in all pre-removal refusals; Vice-Tay zero-refusal control |
| BAR/window placement | boot-3+: plateau achieved, death unchanged |
| Compile storms | boot-9: ZERO compiles in streaming, same death minute |
| Texture memory | boot-6: caps identical trajectory; textures already 167/2321 MB |
| Geometry/LOD content | boot-8: identical plateau and minute |
| RAM headroom | boot-7: +1 GB free at boot, no extension |
| Physical RAM exhaustion per se | boot-9: 400-900 MB free at death |
| Pipeline library coldness | boot-9: library filled, hits at 49 ms, same death |

The remaining variable is the hardware itself: VRAM size (demotion pressure)
and total RAM (backing for demotion). Both are exactly what the port's own
documentation suspects. Nothing in software configuration space remains.
