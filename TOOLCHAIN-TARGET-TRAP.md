# The toolchain target trap: default-target builds silently miss the Agility SDK opt-in

Second entry in the operational-traps series, after INPUT-FEATURE-TRAP.

A Windows translation layer that opts into the D3D12 Agility SDK does so
through exports the executable itself must carry (`D3D12SDKVersion`,
`D3D12SDKPath`) — the linker only emits them in the MSVC target
environment. The project pins `x86_64-pc-windows-msvc` in
`rust-toolchain.toml` and the deployment copies the Agility runtime from
`target/x86_64-pc-windows-msvc/...`, because real builds pass
`--target x86_64-pc-windows-msvc` explicitly.

`cargo build` without `--target` still succeeds — into `target/diag/`
instead of the triple directory — producing a binary that differs only
invisibly: no SDK exports. Everything boots, the window opens, frames
present at full speed, and most pipelines even build (the runtime is
present next to it, after all). What breaks is the edges — in our case a
boot that never issued a single draw call, looking for all the world
like a regression from the memory-eviction change that shipped in the
same binary. An afternoon of suspicion aimed at the wrong diff.

The binary itself tells you, if you read the first screen of the log:
"this executable has no D3D12SDKVersion/D3D12SDKPath Agility opt-in
exports". We grepped the log for crashes and fps and never once for the
opt-in line. Add that grep to the deploy checklist.

Rules that would have prevented it:

- Deploy from the target-triple directory only; delete or ignore
  `target/diag` artifacts on Windows.
- Build with the full form every time:
  `cargo build --profile <p> --target x86_64-pc-windows-msvc ...`
- The runtime warning exists precisely because this is easy to do:
  grep the boot log for "Agility opt-in" before diagnosing anything
  else. A boot without the opt-in is not evidence about any code change.


## Root cause addendum: PATH shadowing

In our case the deeper cause was not the missing --target flag alone:
a chocolatey-installed rustc (C:/ProgramData/chocolatey/bin/rustc)
shadowed the rustup shim in PATH, so even the pinned rust-toolchain.toml
override never engaged — chocolatey rustc knows nothing of rustup target
installations and answers cannot find crate for std for any explicit
target, while quietly building host-target binaries into the default
target directory the rest of the time. Diagnosis: which rustc must
resolve to ~/.cargo/bin/rustc. Fix without reinstalling anything:
invoke ~/.cargo/bin/cargo explicitly (the shim honors the pin), or
reorder PATH. Check first, believe nothing else.
