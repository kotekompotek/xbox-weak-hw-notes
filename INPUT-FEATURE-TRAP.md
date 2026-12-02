# The scripted input that never existed: a cargo profile is not a cargo feature

Operational trap worth its own note because it invalidated weeks of test
results silently.

The emulator's scripted-input diagnostic (`VICTORY_KEYS=20:Enter,45:Down,...`)
drives menu navigation in unattended boots. It is compiled behind
`#[cfg(any(test, feature = "diagnostics"))]`. The project has a `diag` cargo
*profile* (optimized + debuginfo) whose comment even says "release code
generation plus the diagnostics feature" — but a profile cannot enable a
feature. The correct invocation is:

```
cargo build --profile diag -p victory --features diagnostics
```

Every boot built with the bare profile — which is to say, all of them for
weeks — compiled the scripted input down to an empty array. The game never
received a single keypress. "The game is stuck in the menus" was really
"nobody ever pressed a button". Nothing in the logs says so: the env var is
read in the same feature-gated code, so there is not even a warning that it
was ignored.

Lessons:

- If a diagnostic input path is feature-gated, log once at startup whether
  the feature is active and whether the env var was seen. Silent absence is
  the worst possible failure mode for test infrastructure.
- `cargo` profiles and features share neither syntax nor semantics; a
  comment in Cargo.toml claiming they align is not a mechanism.
- When an experiment's outcome is indistinguishable from the experiment
  never running, suspect the harness before the subject.
