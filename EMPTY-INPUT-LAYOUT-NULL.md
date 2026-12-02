# The empty input layout must be a null pointer, not the empty vector's

A Rust-to-D3D12 FFI trap that cost us 148 of 150 pipeline refusals in a
live boot.

## The trap

`Vec::as_ptr()` on an empty vector returns the type's alignment as a
dangling address — for a `D3D12_INPUT_ELEMENT_DESC` that is `0x8`. Pass
it into `D3D12_INPUT_LAYOUT_DESC` with `NumElements: 0` and the runtime
does not see "no input layout"; it sees a count of zero next to a wild
pointer and fails pipeline creation with `E_INVALIDARG` (0x80070057) —
the least descriptive error in the API, at the end of the longest
pipeline-creation call there is.

The legitimate content hits this constantly: modern console games draw
most geometry pull-style — the vertex shader fetches vertex data itself
through buffers, the input-assembler layout is empty by design. Every
one of those pipelines fails, the draws fall back or vanish, and because
each pipeline is tried per frame the log fills with thousands of
identical refusals that look like a shader-translation problem and are
not.

## The fix

```rust
pInputElementDescs: if elems.is_empty() {
    std::ptr::null()
} else {
    elems.as_ptr()
},
```

## The diagnostic habit that finds these

Log the entire pipeline-state description on creation failure. The
offending pointer reads `pInputElementDescs: 0x8` in the dump — a
pointer value smaller than any real allocation is the tell, and 8 is the
alignment of the element type. Then count: 148 of 150 refusals in the
boot shared the value 0x8, which made the correlation overwhelming
before a single shader was inspected. When one garbage value dominates
the failure histogram, the bug is wherever that value is born, not in
the content being processed.

Same class, same audit: any FFI struct carrying pointer+count pairs —
stream-output declarations, viewport arrays, blend-state arrays built
from vectors. Empty in Rust is never null by accident.
