# Capturing the silent death: running the port under cdb

The Xbox-Series GTA VI build running on an 8 GB / GTX 1050 PC died
repeatedly 8-11 minutes into loading with zero evidence: no crash dialog,
nothing in the Windows event log, the emulator log just stops mid-line.

## How to capture it

Debuggers need Windows paths — passing git-bash/MSYS paths (`/tmp/...`) to
cdb makes it print its usage text and exit, which looks exactly like the
silent death you were hunting. The working invocation:

```
cdb.exe -g -G -logo C:\path\to\log.txt C:\path\to\emu.exe run ...
```

`-g` skips the initial breakpoint, `-G` lets process exit pass through, and
`-logo` captures everything — including the automatic register/stack dump
cdb prints when a fatal exception breaks in. No interactive commands are
needed: stdin EOF detaches cleanly afterwards.

## What the capture showed

1. **~108,000 first-chance illegal-instruction exceptions (`c000001d`)**
   during normal operation — noise, not the killer. The x86 build of the
   Xbox title uses instructions the host CPU lacks; the compatibility
   layer emulates them through the first-chance exception channel. Expect
   this on any pre-AVX512/older-AVX2 host; it is expensive but survivable.

2. **The killer: an access violation (`c0000005`) inside
   `VCRUNTIME140!memcpy`, writing to the low address `0xA2E1A0`** — inside
   the console-heap window the emulator reserves below 4 GiB but could not
   commit. The death is not the game detecting the port, and not the GPU:
   it is memory exhaustion. On this host the title commits ~5.4 GB private
   within minutes of loading while the console target owns 10-16 GB; when
   commit fails, the next write into the reserved-but-uncommitted range is
   fatal.

## Implications for weak-hardware ports

- Budget work on the emulator's memory model is the critical path, not
  shader translation: texture/render-target downscaling, eviction, and
  lying about streaming sizes are what stands between menus and the world.
- "No crash anywhere in the logs" on Windows does not mean clean exit —
  it often means nobody was watching. Attach cdb once; the answer is
  usually a five-minute wait.
