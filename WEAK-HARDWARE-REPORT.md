# Weak-hardware report: GTA VI Xbox translation layers on 8 GB RAM / GTX 1050 2 GB

Test host: Intel i5-8300H (4c/8t), 8 GB RAM, GTX 1050 2 GB (driver 582.28),
Windows 10 19045, commit limit ~40 GB (large pagefile). D3D12 Agility runtime
1.614.1/1.620.2 — mandatory on Win10: inbox D3D12 caps at SM 6.5, the title's
shaders are all SM 6.6+.

## Summary of results across three lineages (December 2026)

| | psox fork | Vice-Tay | VIctory-Hydra (Series S) |
|---|---|---|---|
| Account-select fps | 24 | 89 | **139-144** |
| Loading-art fps | — | 17-44 | **63-132** |
| Pipeline refusals | 244 unique, all E_INVALIDARG | 0 (+1 mesh) | 0 (+1 mesh) |
| Furthest progression | loading screens | opening credits | deep world streaming |
| Peak commit | ~14 GB | ~14 GB (Series X) | **7.5 GB (Series S)** |
| Death | device removed | stopped by tester | device removed, min 12-14 |

## Established findings

1. **Pascal is fully capable through Agility**: SM 6.8 reported, wave ops,
   int64 all present. Zero shader-capability refusals in the healthy lineages.
   Mesh-shader absence costs exactly one pipeline in a full boot.

2. **Commit memory is solvable**: Series S halves it to 7.5 GB. With a large
   pagefile an 8 GB machine never approaches commit failure.

3. **The hard wall is the 2 GB card itself.** Death cascade (twice reproduced):
   card memory climbs to ~91% of the 3.4 GB DXGI budget during world streaming,
   pipeline creation starts failing with E_OUTOFMEMORY (hr=0x8007000e,
   `lacks=""`), then even root-signature creation fails, then the device is
   reset (0x887A0007). Eviction (shared-pressure sweep) fires but loses the race.

4. **The failure is invisible to user-mode memory accounting** — working set
   1.5 GB and commit 7.5 GB at death. Only DXGI's `QueryVideoMemoryInfo` shows
   it. Ports need a third watermark (driver memory via DXGI budget) beside
   commit and physical-RAM floors; see HYDRA-DEATH-CASCADE.md.

5. **Input progression is solved** — keybd_event injection through the
   keyboard-stand-in gamepad mapping (Enter=A etc., INPUT-PROGRESSION-GAMEPAD.md).
   Game data folders are portable across the merged lineage (Vice-Tay → Hydra),
   skipping the first-run wizard.

## What would be needed to actually play on this hardware

- Texture-memory admission control keyed to the DXGI budget (throttle
  stream-in/compiles before the driver exhausts), or
- Texture quality reduction (not controllable from outside the title), or
- A card with ≥4 GB VRAM. All evidence says 8 GB RAM is workable; 2 GB VRAM is not.

## Value of this territory

Nothing in either live project's docs covers below 8 GB VRAM (weakest documented:
RTX 2080). The 2-4 GB card class is where the driver-memory watermark design
gets validated. This machine can iterate boot-to-death in ~15 minutes with a
warm shader cache — a cheap regression harness for exactly that work.
