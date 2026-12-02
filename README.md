# Running Xbox Series titles on weak hardware — research notes

Techniques and pitfalls found while bringing a modern console title down to an
8 GB RAM / Pascal-class PC. Each note is self-contained.

- [The Agility SDK toolchain trap](AGILITY-TOOLCHAIN-TRAP.md) — SM 6.6 pipelines
  refused not because of the GPU but because a chocolatey `rustc` silently
  shadowed the MSVC toolchain; how the opt-in exports really work, and how to
  create Agility-runtime devices from test binaries.

- [RDNA to DXIL translation](RDNA-TO-DXIL-TRANSLATION.md) — approximation beats
  refusal: which wrong-but-rendered corners are safe, from the live corpus of a
  GTA-scale title (412/419 compute, 18/18 mesh translating).

- [The DXBC part-alignment trap](DXBC-ALIGNMENT-TRAP.md) — pipeline creation
  fails with E_INVALIDARG when hand-built DXBC containers pack parts tight;
  148/149 live refused pipelines had misaligned bytecode lengths.

- [DXIL typed-UAV stores must write all four channels](DXIL-TYPED-UAV-STORES.md)
  — partial console stores (dmask) are illegal in DXIL; load-modify-write merge
  as the correct lowering, validated 98.5% of a 419-shader compute corpus.

- [Capturing the silent death](MEMORY-WALL-DEATH.md) — debugging a port that
  dies with no evidence: cdb invocation pitfalls, the illegal-instruction
  emulation noise, and the memory-exhaustion memcpy crash it revealed.
- [EVICTION-RACE.md](EVICTION-RACE.md) — the streaming eviction races its own copies on a slow host; deferred unmaps and defensive writes
- [DXIL-SIGNATURE-ALIGNMENT.md](DXIL-SIGNATURE-ALIGNMENT.md) — signature parts must pad names to 4 bytes; the terse-validation-failure diagnostic; PSV0 cross-check requirements for validator 1.8
- [INPUT-FEATURE-TRAP.md](INPUT-FEATURE-TRAP.md) — the cargo profile/feature confusion that silently disabled all scripted input for weeks
- [DXIL-VALIDATION-GUIDE.md](DXIL-VALIDATION-GUIDE.md) — the complete field guide to emitting validating DXIL: container alignment, signature padding/dedup, PSV0 for validator 1.8, typed-store merging
- [EVICTION-PHYSICAL-PRESSURE.md](EVICTION-PHYSICAL-PRESSURE.md) — why commit-charge eviction never triggers on weak machines with big page files, and the physical-memory watermark fix
- [TOOLCHAIN-TARGET-TRAP.md](TOOLCHAIN-TARGET-TRAP.md) — default-target builds silently miss the Agility SDK opt-in; a boot without it is not evidence about any code change
- [EMPTY-INPUT-LAYOUT-NULL.md](EMPTY-INPUT-LAYOUT-NULL.md) — empty Vec::as_ptr() is 0x8, not null: the input-layout trap behind 148/150 pipeline refusals
- [BOOT-SERIES-VERDICT.md](BOOT-SERIES-VERDICT.md) — nine controlled boots, the complete negative-results matrix, and the driver-internal memory wall: death is invariant across every software lever because GPU-memory commitment refusal scales with streaming progress, not knobs
- [PIPELINE-LIBRARY-ANALYSIS.md](PIPELINE-LIBRARY-ANALYSIS.md) — preload never fills the host pipeline library by default (VICTORY_WARM_SHARED), the save-cycle trap that keeps fatal-zone pipelines from persisting, and the correct weak-hardware preload configuration
- [SPIKE-DEATH-ANALYSIS.md](SPIKE-DEATH-ANALYSIS.md) — the loading-completion phase transition: memory death is a demand spike, not a gradual cliff
- [BAR-INVERSION-FINDING.md](BAR-INVERSION-FINDING.md) — the shared_is_small heuristic inverts on asymmetric hosts (2GB card + 8GB RAM)
- [HYDRA-DEATH-CASCADE.md](HYDRA-DEATH-CASCADE.md) — the full cascade instrumentation: E_OUTOFMEMORY pipeline refusal to device reset
- [MEMORY-ARCHITECTURE-COMPARISON.md](MEMORY-ARCHITECTURE-COMPARISON.md) — how DXVK/vkd3d/Hydra differ in memory admission, and what weak hardware needs
- [WEAK-HARDWARE-REPORT.md](WEAK-HARDWARE-REPORT.md) — the structured report: what works, what dies, what would fix it
- [LANDSCAPE-2026-12.md](LANDSCAPE-2026-12.md) — the port project landscape after the DMCA wave: VIctory-Hydra as the surviving merge fork
- [HYDRA-FIRST-BOOT.md](HYDRA-FIRST-BOOT.md) — first Hydra measurements on weak hardware: 139fps menus, half the commit of Vice-Tay
- [DEVICE-REMOVAL-DEATH.md](DEVICE-REMOVAL-DEATH.md) — device reset 0x887A0007 anatomy on 2GB VRAM
- [VICE-TAY-MIGRATION.md](VICE-TAY-MIGRATION.md) — the control experiment that acquitted Pascal hardware: zero pipeline refusals vs psox's 244
- [INPUT-PROGRESSION-GAMEPAD.md](INPUT-PROGRESSION-GAMEPAD.md) — scripted input through the first-run wizard; focus-aware injection requirements
- [SM66-PIPELINE-REFUSALS.md](SM66-PIPELINE-REFUSALS.md) — the resolution of the shader-model investigation
