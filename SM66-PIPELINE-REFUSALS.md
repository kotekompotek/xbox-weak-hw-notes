# Every refused D3D12 pipeline is Shader Model 6.6 — the weak-GPU ceiling

Evidence gathered 2026-12-02 from a GTA VI boot on a GTX 1050 (Pascal)
through the VIctory-lineage translator, log boot-final-22.

## Correlation

- 394/394 refused-pipeline description dumps are `SM 6.6`. Not one is lower.
- The refuse-once guard "the device/runtime does not support the translated
  shader model" never fires (0 occurrences), so either the device claims
  SM 6.6 in `CheckFeatureSupport` or the query itself fails and the gate
  silently opens (`Option::is_some_and` treats `None` as "not proven low").
- The same boot's mesh-support probe logs `host mesh shader support
  mesh=false` — mesh pipelines are refused with "no mesh shaders (or no
  shader model 6.6)". Pascal genuinely lacks mesh shaders, but the bundled
  parenthetical makes the SM question ambiguous.
- Refusals are deterministic per shader: the same compute hash is refused
  again every time the title retries it (147 immediate REF→REF repeats),
  and refused hashes never appear among the 437 successfully created
  compute pipelines. This rules out races and cache artifacts: the input
  itself is rejected.

## What this means for weak-hardware translation

DXIL validation is device-independent: a shader can validate perfectly and
still be refused at `Create*PipelineState` if the device/runtime pair does
not implement its shader model. Translators that target SM 6.6 features
(dynamic resource indexing, heap atomics) must treat the shader-model caps
query as load-bearing, not advisory:

1. If `CheckFeatureSupport(D3D12_FEATURE_SHADER_MODEL)` itself fails, do
   NOT proceed as if the model were supported — fail the pipeline loudly or
   fall back to a lower shader model emission.
2. Gate per feature, not per model: a device can report 6.6 while lacking
   optional parts (WaveSize, 64-bit heap atomics) — check `SFI0` flags
   against `D3D12_FEATURE_DATA_D3D12_OPTIONS*` caps before creating the
   pipeline, as victory already does for atomics.
3. Mesh+SM6.6 are separable requirements; report them separately in logs
   or diagnosis of refusal causes becomes guesswork.

## Open experiment (next)

Offline repro harness: take a cached SM 6.6 DXIL container, build the
minimal matching root signature, and call `CreateComputePipelineState`
directly. Vary one input at a time (shader model declared in the DXIL bit
vs root signature version vs flags) until the E_INVALIDARG flips to
success — the flipped bit is the cause.
