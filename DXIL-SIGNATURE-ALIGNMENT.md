# DXIL signature parts must pad their names to four bytes — or validation says nothing

Second in the DXBC alignment family (the first: part bodies in the container
must start 4-aligned, see DXBC-ALIGNMENT-TRAP.md). This one cost weeks of
black screens and is a cautionary tale about error reporting in validators.

## Symptom

Every pixel and vertex shader the translator emitted failed DXIL validation
with the bare text `Validation failed.` — no detail, no offset, no hint —
while compute shaders, built by the *same* container and bitcode writer,
validated 98% fine. Mesh shaders failed inconsistently (10/18 passed), which
scrambled every theory about what was stage-specific.

## Root cause

`ISG1`/`OSG1` signature parts end with the semantic-name strings. The
validator reads the part as a run of 32-bit words, and the names must pad
the part to a multiple of four bytes. Ours did not: a lone `SV_Target`
output makes a 50-byte part, where dxc emits 52. Whether validation failed
depended on the *length of the semantic names* — `SV_Position` (11+1 bytes)
is naturally aligned and passes, `SV_Target` (9+1) is not — which is why
mesh shaders, dominated by position outputs, sometimes validated and pixel
shaders never did.

The terse error is itself diagnostic once you know the order the validator
checks things: a message like `error: Module bitcode is invalid.` means the
container parsed fine and the bitcode did not; bare `Validation failed.`
means the shader never got that far — suspect the container, not the IR.

## Two more mismatches the same exercise flushed out

The validator cross-checks the `PSV0` part against the module metadata and
reports *detailed* mismatches once versions agree — iterate on those errors
one at a time. What current dxc (validator 1.8) expects:

- `dx.valver` metadata `{1, 8}`, not `{1, 6}` (which constrains PSV0 to the
  old 48-byte runtime info; 1.8 wants 52).
- `PSVRuntimeInfo2`'s last word is the entry point name's offset **in the
  PSV0 string table** — the name (`main`) must be present there, or the
  cross-check reports `EntryFunctionName` is `<null>`.
- The string table order is semantic names first, entry name last; compute
  shaders with no signatures still carry `\0main\0`.

## How this was isolated

Synthetic shaders in the test suite, not the game: a pixel shader that
writes nothing validates (signature path excluded), one constant-output
pixel shader fails (signature path implicated), and a byte-for-byte diff of
the emitted `OSG1` against dxc's own for the *same* logical content — one
`SV_Target` element — showed the missing two padding bytes in seconds. The
game corpus was never needed, and could never have isolated it: the lesson
is to keep minimal synthetic emit-validate tests for every stage.
