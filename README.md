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
