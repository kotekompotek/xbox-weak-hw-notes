# RDNA shader translation for Xbox Series titles: approximation beats refusal

*Research note, 2026-12-02. Lessons from translating the live shader corpus of a
GTA-scale Xbox Series title to DXIL: what actually refuses, and which
approximations are semantically safe enough that a wrong pixel beats no draw.*

## The scale

Live-refusal census from a real boot: 419 compute + 59 vertex/pixel + 18 mesh
containers the title actually uses. After the work described here:
**412/419 compute, 53/59 vertex/pixel, 18/18 mesh translate** — and the
remaining residuals are genuinely hard (descriptors modified after loading,
structured-buffer atomics with unknowable stride).

## Approximations that are safe enough

Ordered by how much they unlocked. The philosophy: the console hardware's
behavior in these corners is defined-but-wrong for the program's intent anyway,
so approximating it keeps the draw alive and the frame correct almost
everywhere that matters.

1. **Unclaimed user SGPRs read as user data (zero-filled).** The title pokes
   values into hardware user registers that no pipeline-record claims (31
   compute containers — the biggest live class, mostly culling). Reading them
   as zeroed user data is what the registers contain at boot anyway.
2. **Interpolation width mismatches evaluate at the instruction's width.**
   When the input records call a varying 16-bit but the interpolation wants
   the dword (or vice versa), the packing is the exporter's opinion, not the
   interpolator's (16 pixel containers). Evaluate as asked; narrow if needed.
3. **Inputs the signature never declares interpolate as zero.** Nothing wrote
   the varying; hardware interpolant is as good as zero (10 containers).
4. **Descriptor metadata words the host cannot know read as zero.** Record
   counts, format and tiling encodings: the host's real views decide what
   sampling does; the metadata word is informational (5 containers).
5. **Compares carry the DPP source injection** — a compare-with-DPP is just a
   compare whose operands are lane-crossed (10 containers).
6. **A mask-phi edge whose argument is untracked contributes bit 0** — consistent
   with the hardware reading the overwritten register in the lanes that run it.

## Mechanical gaps, no philosophy needed

`s_absdiff_i32`, `s_cmovk_i32` (does not write SCC), `s_bfm_b64` (64-bit arm),
`s_bitreplicate_b64_b32`, `s_sext_i32_i8/i16`, `v_ldexp_f32` (exp2-style scale
decomposition), `v_permlane16/v_permlanex16` (per-lane row gather, lanesel =
{S2,S1} as a 64-bit pair).

## What stays hard

- Descriptors modified or selected after loading — the tracer design refuses
  deliberately; the host view model cannot follow.
- Cross-lane operations in vertex/pixel shaders: console wave lanes have no
  host correspondence outside compute quads.
- Buffer writes through memory-backed descriptors.
- Mesh shaders on anything older than Turing/RDNA2: **hardware wall, not
  software**. Factor into hardware requirements from the start.
