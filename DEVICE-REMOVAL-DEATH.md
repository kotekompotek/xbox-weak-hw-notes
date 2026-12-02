# GPU device-removal death on 2 GB VRAM — the final boss on weak hardware

## Signature (reproduced on two independent lineages)

```
WARN  victory_gpu::residency: the PC's memory shared with the card is within
      768 MB of its budget: idle staging let go, new textures above their floor wait
WARN  victory_gpu::queue::behind: a queue still stood at a wait at a present: it was not met
ERROR victory_gpu::host: host GPU device removed ... (0x887A0007)
VIctory: host GPU failure: host GPU device removed ...
```

0x887A0007 = DXGI_ERROR_DEVICE_RESET. No breadcrumbs (DRED unavailable — the
debug layer cannot be enabled on this Windows 10 host at all, even via the
Agility runtime's private D3D12GetInterface: CLSID_D3D12Debug returns
0x887a002d).

- psox boot-24: died the same way ~15 min in, during world streaming.
- Hydra boot-1 (Series S, 720p): died at minute 14, commit only 7.5 GB,
  working set 1.5 GB, fps had been 40-85 on loading art minutes earlier.

## What it is not

- Not RAM commit exhaustion: hydra died at 7.5 GB commit of a 40 GB limit.
- Not shader compilation per se: pipelines were being made successfully
  (4-second driver compiles, but completing).
- Not a pipeline refusal cascade: zero refusals except one mesh shader.

## Working hypothesis

VRAM exhaustion inside the NVIDIA driver: 2 GB card, Series S world streaming,
eviction fighting (`sweep: host copies let go with their slots under pressure`
in the final minute). When a driver-internal allocation fails or the upload
queue wedges behind a huge texture stream-in, the driver resets the device.
Windows TDR (2 s) may compound it: long GPU operations during streaming.

## Mitigation paths (untested)

1. `TdrDelay` registry increase (8-10 s) — standard for compute workloads;
   needs admin + reboot.
2. Victory knobs yet to explore: VICTORY_WINDOWS_BAR_MB, VICTORY_SEND_BAR —
   on a 2 GB card the BAR defaults are meaningless, but upload-ahead depth
   (VICTORY_UPLOAD_AHEAD) and texture prefetch volume may be reducible.
3. Series S + lower resolution reduces render-target pressure but not world
   texture pressure (textures are sized by content, not output).

## Data point for upstream

Weakest documented upstream test hardware is RTX 2080 8 GB. Nothing close to
2 GB VRAM exists in either project's docs — this death mode is genuinely
unexplored territory.
