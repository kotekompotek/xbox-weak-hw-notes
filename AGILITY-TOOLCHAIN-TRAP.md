# The Agility SDK toolchain trap: SM 6.6 on older GPUs with Rust/D3D12

*Research note, 2026-12-02. Applies to any Windows project translating or emitting
DXIL shader model 6.6 — Xbox Series emulation, shader cross-compilation, bindless
rendering — on hardware whose inbox D3D12 runtime caps below SM 6.6.*

## The symptom

Every translated shader validated and compiled, yet **547 of 581 graphics/compute
pipelines were refused at creation** on a GTX 1050 machine, with the device
reporting shader model 6.5 maximum. The shaders needed nothing exotic — they used
`createHandleFromBinding` / `createHandleFromHeap`, which are inherently SM 6.6
DXIL opcodes, so no amount of shader-model down-stamping can lower the floor
(verified experimentally: a per-feature minimal-stamping pass fails validation
because the opcodes themselves are 6.6-only).

## The trap

The actual bug was not in the shaders at all. **All the "MSVC" builds were
secretly GNU builds.** A chocolatey-installed `rustc` at
`C:\ProgramData\chocolatey\bin\rustc` (host `x86_64-pc-windows-gnu`) shadows the
rustup shims earlier in `PATH` in MSYS2/Git-Bash shells — even inside a project
whose `rust-toolchain.toml` pins `1.98.1` with the msvc target, because the
chocolatey binary *is* a real rustc, not a rustup proxy, and ignores toolchain
files entirely.

Consequences of the GNU target for D3D12 work:

1. The MSVC `/EXPORT:D3D12SDKVersion,DATA` + `/EXPORT:D3D12SDKPath,DATA` linker
   arguments (the Agility SDK opt-in) are never applied — GNU ld uses different
   export mechanics — so `d3d12.dll` never redirects to the redistributable
   `D3D12Core.dll` sitting right next to the executable.
2. The process therefore runs on Windows 10/11's **inbox** D3D12 runtime, which
   caps shader model validation below 6.6 even though the *driver* and the GPU
   can execute everything SM 6.6 validation-wise (Pascal GTX 1050 included).
3. Every SM 6.6 pipeline creation fails — not with a clear error, but with
   `E_INVALIDARG` or worse. (The NVIDIA driver can even crash inside stream-out
   forms of the same compile, which is why a pre-creation capability check is
   mandatory.)

Diagnosis one-liner: `rustc -vV | grep host` — if it says `gnu` on a machine
where you expect msvc, you are in the trap.

## The fix

```sh
# rustup shims must precede chocolatey in PATH
export PATH="$HOME/.cargo/bin:$PATH"
rustc -vV | grep host   # x86_64-pc-windows-msvc
```

Then **purge the cargo target dir**. Cargo keys host artifacts by compiler
version, not by the host triple of the compiler itself; a workspace built by a
gnu-hosted rustc and then by an msvc-hosted one mixes incompatible objects in
`target/debug/deps` (`can't find crate for core`, `windows_link`/`unicode_ident`
mismatch errors). `cargo clean` once, rebuild, done.

For test/tool binaries that do not carry the exe exports, devices can still be
created on the staged runtime explicitly — `D3D12GetInterface` from the System32
shim gives `ID3D12SDKConfiguration1`, whose `CreateDeviceFactory(version, path)`
yields a factory producing Agility-runtime devices regardless of the process's
default runtime. This unlocks full hardware validation of SM 6.6 DXIL on GPUs
the inbox runtime would refuse (test suite went from 88 environment-skips to
321/327 executing on a Pascal GTX 1050).

## What does *not* port

- **Mesh shaders are hardware-gated** (Turing+/RDNA2+). No runtime tricks help;
  Pascal and pre-Xe Intel cannot execute mesh shader pipelines at all.
- 64-bit atomics on typed/heap resources (`SFI0` bits) are feature support, not
  validation level — check `CheckFeatureSupport` and refuse cleanly.


## Operational addendum: the build-time staging trap

The opt-in mechanism evaluates at *build time*: the build script emits the
`/EXPORT` linker arguments only if `D3D12/D3D12Core.dll` already sits in the
target profile directory **when the build script runs**. `cargo clean` wipes
that directory — so after every clean, copy the runtime in *before* the first
build or the binary silently loses the exports again. Symptoms of the loss:
the startup warning "is present, but this executable has no
D3D12SDKVersion/D3D12SDKPath Agility opt-in exports" and a boot-log full of
"device/runtime does not support the translated shader model ... required=6.6".

Keep a canonical copy of the redistributable outside `target/` and re-stage
mechanically:

```sh
cp /path/to/keep/D3D12Core.dll target/<triple>/<profile>/D3D12/
touch apps/*/src/main.rs   # force the app crate (and its build script) to re-run
cargo build ...
# look for: "opting the host D3D12 runtime into Agility SDK <version>"
```
