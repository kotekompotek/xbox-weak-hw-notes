# DXIL typed-UAV stores must write all four channels

When translating console (GCN/RDNA) shaders to DXIL, typed buffer/image
stores fail validation — and pipeline creation with E_FAIL (`0x80004005`) —
if the store writes fewer than four channels.

## The trap

RDNA store instructions carry a channel mask (`dmask`) and partial stores
are the norm: `buffer_store_format_x` writes one channel, `image_store`
with `dmask=0b0011` writes two. The naive translation emits
`dx.op.bufferStore`/`textureStore` with the same partial mask and undef in
the unwritten lanes.

The DXIL validator rejects every one of these:

```
Function: main: error: store on typed uav must write to all four
components of the UAV.
```

D3D12 enforces it at pipeline creation too: the shader "compiles", the
pipeline refuses, every draw depending on it is dropped.

## The fix: merge the unwritten channels from memory

The console semantics for an unwritten channel are *keep what memory
already has*. The only correct DXIL shape is load-modify-write:

1. before the store, emit a typed load (`bufferLoad`/`textureLoad`) of the
   same element or texel — side-effect free, out-of-range lanes read zero;
2. overwrite the undef lanes of the store value with the loaded channels;
3. store with mask `0xF`.

Out-of-range stores stay safe: the store itself is what the hardware drops,
and the merge load of an out-of-range element just reads zero.

Measured effect on a live RDNA shader corpus (GTA VI Xbox build, 419
compute programs): validation pass rate went from roughly half to
**406/412 (98.5%)** — the failures that remain are unrelated descriptor
classes.

## Notes

- Do not "fix" this by storing undef or zero to the unwritten channels:
  typed stores really write all four channels on hardware, and undef lanes
  become garbage — you will corrupt neighboring data in the same texel or
  element, which for culling/streaming compute shaders is worse than
  dropping the draw.
- The standalone `dxil.dll` validator (DxcCreateInstance,
  CLSID_DxcValidator) reports real per-instruction errors for compute
  shaders. For graphics stages it reports a bare "Validation failed." even
  for shaders the runtime accepts — treat its verdicts as compute-only
  until the graphics containers are byte-perfect.

Related: [DXBC-ALIGNMENT-TRAP.md](DXBC-ALIGNMENT-TRAP.md),
[RDNA-TO-DXIL-TRANSLATION.md](RDNA-TO-DXIL-TRANSLATION.md)
