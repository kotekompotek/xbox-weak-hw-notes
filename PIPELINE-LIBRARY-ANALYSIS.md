# Pipeline library analysis: the E_INVALIDARG question and the save-cycle trap

Investigation of the recurring boot-log line
`pipeline library: made <hash> in N ms (the library did not load it: Параметр задан неверно.)`
(E_INVALIDARG), 43 occurrences in boot-4's end-of-run trail dump.

## Verdict on E_INVALIDARG itself: mostly not a bug

1. The trail is a 96-entry ring buffer dumped at failure time — it shows only
   the final minutes (streaming). Selection bias: during streaming the game
   creates pipelines for newly activated content, which no earlier run ever
   reached-and-saved, so every LoadPipeline miss (E_INVALIDARG = name not in
   library, per D3D12 semantics) is expected.
2. Successful loads emit a different trail line and none appear in the fatal
   window — consistent with "fatal-zone pipelines are never in the library",
   not with corruption.

## Finding 1: `victory preload` does NOT fill the host pipeline library by default

`apps/victory/src/warm.rs`: unless `VICTORY_WARM_SHARED=1` is set, warm/preload
only populates the **driver's internal cache** (keyed by program path + card).
The host pipeline library (`host-pipelines.bin`) — the thing LoadPipeline
actually reads at runtime — receives entries only from live runs' saves (or
from `fill_library` when WARM_SHARED=1). Measured: after two full preload
passes, host-pipelines.bin was only 3.69 MB — the content saved by live boots
alone. (An RTX user's library per in-tree comments reaches 4.78 GB.)

Practical consequence: preload did reduce compile storms (driver cache hits:
tens of ms instead of seconds per pipeline) — confirmed in boot-4/5/6 — but
every streaming pipeline still costs a driver-cache-hit creation at the worst
possible moment, versus ~1 ms for a library hit.

## Finding 2: the save-cycle trap — fatal-zone pipelines never persist

Library saves run at 180 s intervals (`VICTORY_LIBRARY_SAVE_BUSY_S`, first
save also waits a full interval). Boots on this machine die at streaming
minute 7-9. Pipelines created during minutes ~6-9 — exactly the fatal zone —
are therefore never saved before death. Every subsequent boot re-creates them
during the spike, adding compile-thread memory pressure at the worst moment.
`VICTORY_LIBRARY_SAVE_MADE=N` (burst-save after N additions, at most every
20 s) exists precisely for this class of problem per in-tree comments
("one made 708 pipelines, died 43 s into the game and left the library as it
was at launch") but is off by default (0).

## Finding 3: memory cost asymmetry

A library hit is a driver-side deserialization (~ms, little transient memory).
A driver-cache-hit creation still constructs pipeline objects on compile
worker threads. During the loading-completion spike — when free physical RAM
is measured at 96-99 MB — the difference between the two paths is the
difference between compile threads costing ~nothing and costing hundreds of
MB of transient allocations. Even though compile storms are not the spike's
driver (boot-5/6 controlled for that), they add pressure at exactly the wrong
time.

## Recommended experiment chain (boot-9)

1. `VICTORY_WARM_SHARED=1 victory preload --used` — fill host-pipelines.bin
   with every pipeline earlier runs used (resumable; driver cache makes it
   fast on second pass).
2. Boot with `VICTORY_LIBRARY_SAVE_MADE=50` — incremental saves capture even
   fatal-zone pipelines before death, so each boot converges further.
3. Measure: compile-thread activity during streaming (compilemem lines),
   survival time, spike slope.

Expected outcome on 8 GB: death still (game asset demand is the wall) — but
this isolates the game's own demand completely cleanly, finishing the
control series, and the configuration is the correct recommendation for all
weak-hardware users regardless.

## Upstream note

The defaults interact badly for exactly the machines that need preload most:
WARM_SHARED off + SAVE_MADE 0 + 180 s save cadence means a machine that dies
during streaming gets almost nothing from preload into the library and never
accumulates fatal-zone pipelines across attempts. Consider: WARM_SHARED=1
default when `--used` is passed (the code path already exists and is
fingerprint-aware), or a note in the preload completion output.
