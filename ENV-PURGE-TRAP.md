# The environment-purge trap: `victory play` silently strips user switches

## Finding

`victory play` (the launcher path — also what a double-clicked victory.exe does)
sanitizes the process environment before starting the title
(`apps/victory/src/play.rs`, `prepare`):

```rust
let leftover = leftovers(std::env::vars_os()...);
for k in leftover { std::env::remove_var(k); }   // every VICTORY_* not in KEPT
for (k, v) in &s { std::env::set_var(k, v); }    // then the launcher's own set
```

`KEPT` is 16 entries — paths (VICTORY_HOME, VICTORY_CONFIG, cache/data dirs)
and input options (mouse, prompts). **Every memory, texture, engine-patch,
library, or GPU-tuning switch set in the shell is deleted before the game
starts.** The removal is silent: no line in the log says a switch was dropped.

## Consequence for the boot series

boots 3-10 of the weak-hardware series set their knobs as shell environment
variables in front of `victory play`. None of them — VICTORY_WINDOWS_BAR_MB,
VICTORY_SEND_BAR, VICTORY_TEXTURE_BUDGET_MB, VICTORY_TEXTURE_EDGE_MAX,
VICTORY_LOWSPEC_ADAPTIVE, VICTORY_LOW_SHADOWS, VICTORY_LOD_SCALE,
VICTORY_SMALL_CULL, VICTORY_WAIT_RESIDENT, VICTORY_LIBRARY_SAVE_MADE,
VICTORY_STREAM_POOL_MB, VICTORY_WORLD_DIST_SCALE — ever reached the game.
Verified directly: engine patches print `engine ... at title+0x...: Done` lines
when applied, and zero such lines appear in any boot log, while execution
provably passed through apply_asked (the surrounding frame-rate and
submit_merge lines are present).

What this invalidates: every negative knob result. Texture caps, LOD scale,
BAR placement, lowspec adaptive — none were actually tested. The boot-series
measurements that remain valid are the config-independent ones: the spike
telemetry, the memory-domain accounting, the death-minute invariance (all
boots were effectively identical configuration), the compile-free death of
boot-9 (library warmth was real — preload runs do not go through play's purge,
and `loaded=40` hits were measured), and boot-7's RAM-headroom result (that
difference was physical, not a switch).

## The intended delivery channels

1. `victory play --set VICTORY_X=value` (repeatable) — merged into the
   launcher's environment set after the purge.
2. Lines in `%LOCALAPPDATA%\victory\victory-settings.txt` — any non-MENU
   `VICTORY_*` key passes through (`settings()` merges them into `s`).
3. `victory run` directly — no prepare, no purge; the shell environment is
   read as-is. This is what scripts/play-foxhound.ps1 uses.

## Upstream note

The purge is intentional hygiene (stale experimental switches must not leak
across versions), but silent stripping of a currently-valid switch is a foot
-gun: a user who reads the source, finds a knob, and exports it in front of
the launcher gets no warning and no effect. Recommend either a startup line
listing dropped switches ("ignoring VICTORY_X set outside --set/settings")
or a mention in the launcher --help near --set.
