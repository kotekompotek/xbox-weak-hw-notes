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
