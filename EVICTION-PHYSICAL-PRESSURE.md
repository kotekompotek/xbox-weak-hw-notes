# GPU-memory eviction must answer physical memory pressure, not commit charge

Found while running a console translation layer on an 8 GB machine.

## The blind spot

D3D12 translation layers keep shadow copies of emulated GPU resources in
host memory and evict the unused ones under memory pressure. The natural
pressure signal is the system commit charge against the commit limit
(`K32GetPerformanceInfo`: `CommitTotal / CommitLimit`). On a well-endowed
machine that works, because the commit limit is RAM plus a modest page
file and the machine genuinely runs out at roughly the same time either
way.

Weak machines invert it. They are exactly the machines whose owners (or
whose Windows, automatically) size the page file generously — 8 GB RAM
with a 28 GB page file here — because small RAM is *why you need one*.
The commit limit is then ~36 GB. A workload paging itself to death at
10 GB of commit sits at 28 % of the limit: a commit-watermark eviction
never triggers, ever, while the machine thrashes at 0.1 fps. The
watermark is calibrated for a world where commit limit approximates
physical memory, which is precisely false on the hardware that needs the
eviction most.

## The fix

Drive eviction from *physical* memory pressure instead (or in addition):
`GlobalMemoryStatusEx` gives `ullTotalPhys`/`ullAvailPhys`. Evict when
physical use passes a high watermark (85 % worked as a starting point)
enough bytes to reach the low one (80 %), the same hysteresis shape as
the card-budget eviction. Evicted shadow resources free commit the
kernel can actually reclaim, which is what relieves the thrash. The
measurement is system-wide — other processes count too — which is the
correct conservative reading for thrash prevention.

Cost of being wrong in the other direction is mild: over-eviction costs
re-upload bandwidth on the next use, which is always cheaper than paging.

## Notes for implementation

- Once per presented frame is often enough; the measurement is a single
  syscall.
- The hysteresis matters: without it the evictor flaps, re-uploading
  what it just dropped.
- This is orthogonal to the card's own segment budgets (local and
  shared), which still need their own watermarks — the driver fails
  submissions when shared-segment use passes its budget
  (`DXGI_ERROR_DEVICE_REMOVED` 0x887A0007), a separate death entirely.
