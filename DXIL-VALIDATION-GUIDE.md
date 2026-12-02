# Emitting DXIL that validates: the complete field guide

Everything a console-to-D3D12 shader translator must get right for the
DXIL validator (dxc's `dxil.dll`, validator 1.8), distilled from bringing
a live RDNA→DXIL translation of a 26,000-shader console game corpus from
1/53 to 50/53 pixel+vertex validation, 411/412 compute, 18/18 mesh.
Every rule here was learned from a validator failure, and each is the
kind of fact that costs days when you do not know it. The audience is
any project emitting DXIL containers by hand — console translation
layers, homebrew shader toolchains, recompilation pipelines.

The single most important diagnostic fact first:

**`Validation failed.` with no detail means the failure is in the
container structure, before the bitcode is even read.** When the bitcode
is the problem you get `error:` lines with specifics. Terse failure ⇒
suspect the container, the signatures, the PSV0 part — not the IR.

Second most important fact: **`dxc -dumpbin` parses unsigned containers
fine**, even though the validator refuses them. You get readable
ISG1/OSG1/PSV0 tables plus full bitcode disassembly. Byte-compare your
emitted parts against dxc's own output for a logically identical HLSL
shader; the difference is always visible within minutes. This technique
cracked every issue below.

## The rules

### 1. Container parts are 32-bit aligned, period

Each part in the DXBC container starts at a 4-byte-aligned offset and is
sized to a multiple of four, zero-padded. An odd-length signature or PSV0
part misaligns everything after it and the runtime refuses pipeline
creation with `E_INVALIDARG` (0x80070057) — *not* a validation error, so
it surfaces far from the cause. Measured on live pipelines: 148/149
refused pipelines had a misaligned bytecode part; zero after the fix.

### 2. Signature parts pad their string tail to four

`ISG1`/`OSG1` end in the semantic-name strings, and the part size must be
a multiple of 4. `SV_Target` (9+1 bytes) leaves a lone-output part at 50
bytes where dxc emits 52. Whether validation fails is an accident of name
length — `SV_Position` (11+1) is naturally aligned — which scrambles
every stage-specific theory. Pad the tail with zeros to the next
multiple of four.

### 3. The string table deduplicates by string, for every element

dxc keys the name table by the semantic string: two `COLOR` rows point at
one shared `COLOR`, not two copies. The validator rebuilds the part from
the module metadata and byte-compares; duplicates are never reproduced,
so every multi-input shader fails with `Container part 'Program Input
Signature' does not match expected for module`. Key by the string for
system values *and* generics alike.

Element layout is otherwise as documented (32 bytes each: stream, name
offset, semantic index, system value, component type, register, mask +
always-reads/never-writes bytes, padding). Component types differ between
the binary part (DxilProgramSigCompType: float32=3) and the bitcode
metadata (DXIL::ComponentType: F32=9) — they are different numbering
spaces; do not mix them.

### 4. PSV0 must match the validator version you declare

For validator 1.8 (`dx.valver` metadata `{1,8}`, not `{1,6}`):
- `PSVRuntimeInfo` is 52 bytes (runtime info version 2 layout), where
  1.6 accepted 48. Wrong size ⇒ exact-size mismatch errors that at least
  point at the problem.
- The last word (bytes 48..52) is the entry point name's **offset in the
  PSV0 string table**, and the name (`main`) must actually be in the
  table — after any semantic names, or alone (`\0main\0`) for compute.
  Missing ⇒ `EntryFunctionName is <null>` mismatch.
- String table order: semantic names first, entry point last.

The validator cross-checks PSV0 against module metadata field by field
and reports detailed mismatches once the versions agree — iterate on
those one at a time, they are accurate.

### 5. Typed UAV stores must write all four channels

`dx.op.bufferStore`/`imageStore` on typed UAVs fails validation unless
the store mask is 0xF. Console shaders write partial channels constantly
(compiler-optimized component packing). The conforming emulation: load
the element first (`bufferLoad`/`textureLoad` — side-effect free),
extract the unwritten channels, and store all four with the unwritten
ones merged in. Costs one extra load per partial store. Compute
validation on the corpus went 6/11 → 11/11 on the sample set, 406→411
of 412 overall. Remember to remove any earlier rejection of partial
stores or the merge is dead code.

### 6. Everything else that was *not* the problem

For the record, having been checked: `dx.op.storeOutput` takes the opcode
as first intrinsic argument (the helper inserts it); view-id state
metadata is required in graphics shaders but present did not fix pixel
validation alone; interpolation modes live in metadata but not in the
binary part so they cannot mismatch; input ordering must agree between
part and metadata but console containers are already row-ordered in
practice.

## Methodology notes that made this tractable

- Synthetic minimal shaders, not the game: a pixel shader writing nothing
  validates (rules out the store path); one constant-output pixel fails
  (implicates signatures); byte-diff the parts. The 59-shader live corpus
  could never have isolated these — keep emit-validate tests per stage.
- Cache invalidation: after fixing the emitter, verify your shader cache
  keys actually include the emitter inputs, or stale translations hide
  the fix entirely (one full boot was lost to this).
- The census lie: aggregate validation statistics must show the first
  concrete `error:` line, not the most common line — `Validation failed.`
  dominates any histogram and carries no information.
