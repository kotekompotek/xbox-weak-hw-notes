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

## CONFIRMED root cause (same day, hours later)

`CheckFeatureSupport(D3D12_FEATURE_SHADER_MODEL)` on the machine, driver
582.28 (Jan 2026 — newest branch), Windows 10 19045:

- input 0x66 returns **0x65** — the device is clamped to Shader Model 6.5.
- input 0x67 is rejected E_INVALIDARG by the inbox runtime entirely.

Every refused pipeline is SM 6.6, every successful one is below: the
E_INVALIDARG refusals are the device honestly reporting that it cannot run
Shader Model 6.6. No translator fix at the pipeline layer can change that.

### Why victory never refused them early

The shader-model gate only fires when the caps query *succeeds* and reports
a lower model. On this machine the gate never fired — the query path inside
the Agility-loaded process either returns nothing usable or the comparison
never sees `0x65 < 0x66`. A caps query that errors out must be treated as
"unsupported", never as "proceed".

### The hard consequence for weak-hardware translation

`ResourceDescriptorHeap[]` / `SamplerDescriptorHeap[]` dynamic indexing —
the mechanism behind root signatures with
`CBV_SRV_UAV_HEAP_DIRECTLY_INDEXED` — is a Shader Model 6.6 feature. A
translator whose binding architecture is built on heap indexing has a hard
floor at SM 6.6 hardware: Pascal (GTX 10xx), all pre-Turing NVIDIA, and
anything whose driver caps below 6.6 cannot run its output at all, no
matter how valid the DXIL. The weak-hardware path requires a bindful
(descriptor-table) emission tier targeting SM 6.5 or lower — a separate
backend, not a flag.

## Resolution (2026-12-02 evening): control experiment verdict

Every capability hypothesis was measured and exonerated on the GTX 1050
through the Agility device itself: shader model 6.8, wave_ops=true,
int64=true, ResourceBindingTier=3, tiled resources 3. Yet psox still refused
244 pipelines deterministically per shader, spread across 83 distinct root
signatures, zero overlap with successes.

**The control experiment settled it**: the Vice-Tay lineage (same VIctory
ancestry, independently continued) was built and booted on the *same machine,
same game files, same driver*. Result: `refused_attempts=0` across the entire
boot — every pipeline the game requested was created. Same shaders, same GPU,
same DXIL feature demands. The refusals are therefore a defect of the psox
lineage's pipeline construction or shader emission, **not a hardware, driver,
or capability limit**. Pascal exonerated in full.

Practical consequence: work continues on the Vice-Tay lineage rather than
backporting individual fixes. Bonus measurements from the same boot: Vice-Tay
renders the account picker at 89 fps where psox managed 24-28, carries an
in-game telemetry overlay (fps/CPU/GPU/VRAM), sizes its caches for 8 GB
machines automatically (small-memory profile), and ships a memory-aware
shader-compile scheduler that learns per-shader compile costs. For anyone
maintaining a fork: diff against Vice-Tay before diagnosing further.
