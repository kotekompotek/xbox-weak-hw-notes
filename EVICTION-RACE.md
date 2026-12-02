# The streaming eviction races the copies it is supposed to wait for

Grand Theft Auto VI's silent death on an 8 GB host is not an assertion, not
an anti-tamper trip and not a commit-limit refusal. Captured under cdb it is
an access violation writing memory the streaming system has already given
back — and the shape of the race is portable knowledge for anyone running a
memory-rich console title on memory-poor hardware.

## The mechanism

The title's streaming eviction unmaps or decommits physical pages the moment
it believes the consumer is done with them. That belief is calibrated on the
console's timings: a DirectStorage read or a CPU copy into the pages has
finished by the time eviction considers them. On a host ten times slower the
same copy is still in flight when the pages go away, and its next write
faults. Nothing in Windows reports this as what it is — the process simply
dies in a `memcpy` inside the title or inside the translation layer, in
memory that looks like it was never committed.

Telling evidence:

- the crash is deterministic per build but the faulting address, the copying
  frame and even the module it lands in vary run to run — a race, not a
  logic bug;
- allocation and commit failures are *not* what kills it: the crash log
  never shows `ERROR_COMMITMENT_LIMIT`, and the commit plateau (5.8 GB of
  8 GB) is far below the commit limit (RAM + pagefile);
- the faulting write targets memory *below 4 GiB* in regions the title
  committed and then decommitted itself, or physical-page views unmapped by
  eviction;
- lying about the console model (Series X's 16 GB instead of Series S's 10)
  makes eviction lazier and measurably extends survival — past the usual
  death window — without fixing anything.

## What did not work

Making copies cheap (`COPY_MODE=plain` instead of write-watched copies)
changed nothing: the crash is not in the copy-cost machinery, it is in what
the copies land on.

## Mitigations that move the needle

1. **Deferred unmaps.** Physical-page unmaps mature on a grace period
   (five seconds here — far longer than any in-flight copy, short enough
   that the deferred memory stays bounded). A map into the range cancels the
   pending unmap first. On the console this is wrong — unmap is immediate —
   so tests keep the immediate semantics and the grace is a host workaround
   only. This is `victory`'s `xmem` now; it is a small, portable patch for
   any emulator with a physical-page abstraction.
2. **Defensive descriptor writes.** The crash's hottest single frame is the
   GPU device object's `CreateShaderResourceView` (device vtable slot
   `0x90`, exactly where PC D3D12 has it): writing the view tag into the
   title's placed descriptor-heap memory faults when that memory is gone.
   Handles are checked against the live heap registry; a handle no live heap
   covers is reported once and skipped. A wrong descriptor beats a dead
   process — the project philosophy of degrade-don't-die, and the log then
   tells you how often the race would have killed you.
3. **The console-model lie as a diagnostic.** If survival time changes with
   the memory size you report, eviction timing is your killer. Cheap and
   decisive before you instrument anything.

## How to capture your own silent death

`cdb -g -G -logo out.txt -cf cmds.txt your-emulator ...` with
`sxe -c ".echo AV-HIT-HERE;kb 30;r;!analyze -v;q" av` in `cmds.txt` turns
the silent exit into a stack, registers and the exact faulting address.
`EXCEPTION_PARAMETER1` of 1 means a write fault; parameter 2 is the address
that no longer exists. Compare it against your emulator's memory regions:
ours was title memory below 4 GiB, decommitted by the title's own streaming
under pressure it could not feel on the console.
