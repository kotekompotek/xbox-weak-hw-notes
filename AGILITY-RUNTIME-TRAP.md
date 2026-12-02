# The Agility runtime trap: valid DXIL dying on Windows 10's inbox D3D12

How 394 pipeline refusals on a GTX 1050 were traced to device creation,
not shader translation — and the one-object fix.

## Symptom

Every Shader Model 6.6 pipeline — compute and graphics — refused at
`Create*PipelineState` with `E_INVALIDARG`, while:
- root signature creation never failed (0 refusals),
- DXIL validation never failed (0 failures),
- the input layout was correct (NULL for empty, per EMPTY-INPUT-LAYOUT-NULL).

Both halves valid individually, yet the combination refused — deterministically,
per shader, every retry.

## Diagnosis chain

1. Windows 10's inbox d3d12 runtime predates Shader Model 6.6 (Microsoft:
   SM 6.6 ships with Windows 11 or the Agility SDK). It caps the shader-model
   feature query at 6.5 and refuses SM 6.6 pipelines at creation time —
   the validation there is stricter than the offline validator.
2. The hardware was never the ceiling: NVIDIA's driver exposes SM 6.6+ on
   Pascal (a GTX 1080 Ti reports model 6.8 and runs the same title playable
   once the redistributable runtime is engaged). The runtime is the gatekeeper.
3. The translator's device was created with plain `D3D12CreateDevice` —
   the inbox runtime — while root signatures were serialized through the
   Agility object chain. A mixed runtime: everything validated against the
   new runtime, everything executed on the old one.
4. The executable had no `D3D12SDKVersion`/`D3D12SDKPath` export-table
   entries, so the loader redirector never engaged either. Byte-scanning a
   binary for those names is not evidence: they can be GetProcAddress
   string constants instead of exports. Parse the export table.

## The fix (victory-psox commit 702b146)

Create the device through the Agility configuration chain — the same chain
already used for serialization, no linker exports or delay-loading needed:

```
D3D12GetInterface(CLSID_D3D12SDKConfiguration, ID3D12SDKConfiguration1)
  -> CreateDeviceFactory(sdk_version, "D3D12")   // reads D3D12Core.dll's export
  -> ID3D12DeviceFactory::CreateDevice(adapter, FL_12_0, ...)
```

Log line after the fix: `host device on the Agility runtime`.

## Before / after (same machine, same boot procedure)

| | device | fresh pipelines created | SM 6.6 refusals |
|---|---|---|---|
| SDK 1.616, inbox device | inbox | **0** (only cache loads) | 246 and climbing |
| SDK 1.620.2, factory device | Agility 620 | **239+ and climbing** | 66, frozen |

The residual 66 refusals are the same shaders on both runtimes — a
feature-level problem independent of the runtime (suspects: 64-bit heap
atomics, wave size, compute derivative ops Pascal lacks in hardware),
under investigation.

## Rules for translators on weak hardware

1. The device runtime decides what shader models can execute, not the
   validator, not the serializer, not the driver alone. Align all four or
   every error message will lie about the cause.
2. Treat a caps query that fails as "unsupported", never as "proceed" —
   a `None` shader-model gate silently passes shaders into certain refusal.
3. SM 6.6 dynamic resource indexing (`ResourceDescriptorHeap`) is a hard
   floor for heap-indexed translation architectures; Windows 10 machines
   need the redistributable runtime engaged for real, verified in the log,
   not assumed from a dll sitting beside the exe.
