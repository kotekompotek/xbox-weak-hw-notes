# The DXBC part-alignment trap: E_INVALIDARG at pipeline creation

When emitting DXIL shaders by hand (translating from another ISA, writing a
custom backend), a pipeline creation failure with `0x80070057`
(E_INVALIDARG) — after the shader itself "compiled" fine — can come from the
**container layout**, not the shader code.

## Symptom

- `CreateGraphicsPipelineState` fails with E_INVALIDARG.
- The DXIL bitcode is valid, the root signature matches, all state looks sane.
- In one live capture, 148 of 149 refused graphics pipelines had at least one
  shader whose `BytecodeLength` was not a multiple of 4.

## Cause

In a DXBC container, each part's data must sit at a 4-byte-aligned offset,
zero-padded past its declared size. A naive serializer packs parts tightly
(`offset += 8 + len`); signature (ISGN/OSGN/PSV0) parts often have odd
lengths, misaligning everything after them and the total container size.
The runtime rejects such containers at pipeline creation.

## Fix

```rust
offset += (8 + d.len() + 3) & !3;   // part stride, not 8 + len
// after each part's data:
while out.len() % 4 != 0 { out.push(0); }
```

The declared per-part length stays the true length; the padding is outside
it but inside the hashed region, so compute the container MD5 after padding.

Related: [AGILITY-TOOLCHAIN-TRAP.md](AGILITY-TOOLCHAIN-TRAP.md) — the runtime
side of getting SM 6.x pipelines to create at all on older GPUs.
