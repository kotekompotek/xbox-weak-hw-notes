# The streaming-progress watchdog — root cause of all in-world deaths (2026-12-03)

## Summary

Every in-world run ends at the same image offset `+0x2279daa` with exception
`0x80000003` (int3), regardless of version (v2.0/v2.1) or reducer configuration.
Disassembly of the prepared image shows this is the title's own deliberate
self-termination: a streaming-progress watchdog.

## Mechanism (offsets in the prepared scarlett image)

- Watchdog routine spans roughly `+0x2279a30`..`+0x2279d60`:
  - reads a progress/state struct, computes a rate value with float math
  - builds a 1024-entry dword work array on the stack, dispatches parallel work
  - per element: bit test against a residency bitmap — context object at
    `+0x4d9eda0`, bitmap base pointer at ctx+0x290, index masked to 22 bits
    (4M asset ids), dword index = id/32, bit = id%32
  - sums positive results into ebx
- Verdict logic at `+0x2279d8f`:
  - if any bit set (ebx != 0) → exit normally
  - if zero bits set: read g1 byte (at image rva 0x7446279) via accessor `+0x48ebc0`
    and g2 byte (rva 0xab731e0)
  - crash if g1 > 1 (post-boot state) OR g2 bit0 set (loader pumping)
- `int3` trap at `+0x2279daa` with jmp-back stub — deterministic crash site.

## The loader-active flag (g2)

The writer at `+0x1c82b38` (function starting `+0x1c82b20`):
- sets g2=1, then spins in a pump loop calling frame-step and virtual progress
  functions (`+0x22159f0`, `+0x1474e00`, `+0x9d8ec0`, `+0x54f5080`, virtual call
  `[rax+0x10]`) until completion, then clears g2=0 at `+0x1c82c14`.
- This is the world-load pump. The watchdog runs inside this phase.
- g2 is also tested at `+0x9da9c3`, `+0x110c77e` and by the accessor the
  watchdog prologue calls (`+0x1f8b540` region).

## Callers of the watchdog

- `+0xca33ef` and `+0x110c779` — the latter sits right before a `cmp g2,1`.

## Interpretation

"Loader pumping but zero streaming slots resident" = broken beyond recovery,
from the title's perspective. On 8 GB/2 GB hardware, streaming starves to a
full stall minutes into the first cinematic; the watchdog fires deterministically.
The memory-status query 2 ms before death is the crash-dump chain (first and
only call in the run — Hydra logs once), not the trigger.

Content reducers (foliage/iter/shadow tier 0) cannot help: the cinematic's
mandatory streaming set is not world-detail content. boot-16's 35-minute v2.0
survival remains the anomaly to explain — possibly slower fps meant fewer
watchdog evaluations per minute, or the streaming load differed.

## Open experiment directions

1. `VICTORY_TITLE_MEMORY_LIMIT_MB=12288` — bigger Level-3 physical pools (boot-21)
2. `VICTORY_STREAM_POOL_MB` sweep 512/768/1024 — less churn vs mandatory-fit tradeoff
3. Whether the stall is raw exhaustion or a pressure-triggered admission deadlock
   in Hydra's texture pipeline (fixable upstream if the latter)
4. Skipping the intro cinematic (if input allows) to reach the smaller-radius
   gameplay streaming set

## boot-24 survival anomaly (2026-12-03)

boot-24 (clean formula + keys-file + INPUT_RECORD, no experimental knobs) survived
**26+ minutes in-world** vs boot-20/22's 7-10/2 min. Key structural difference:
after ~4 min of visible intro cinematic, the game entered a ~9-minute BLACK-SCREEN
heavy streaming phase (2-3 draws/frame, 29fps), then emerged into a continuing
daytime coast cinematic. During black-screen streaming the watchdog never fired —
consistent with the model: the watchdog kills when streaming requests go UNFULFILLED,
and bulk sequential loading can actually progress at ~150 textures/5s throughput,
while the panning visible-city phase demands more concurrent assets than the pipe
delivers. Survival correlates with the demand/throughput ratio of the current scene,
not wall-clock time. boot-16's 35-min record presumably had a similarly lucky
scene sequence. The lever against the watchdog is therefore: increase streaming
throughput or reduce concurrent demand (WORLD_DIST_SCALE already at 0.2).

## boot-24 death forensics — the TWO death modes are now separated (2026-12-03)

boot-24 survived **~36 minutes in-world** (record, tied/past boot-16's 35) and died
NOT by the streaming watchdog but by **host GPU device removal** at 07:08:53 UTC:
`relay: the device was lost before fence value 182133 was reached … device removed:
DXGI_ERROR_DEVICE_REMOVED` (driver: GPU will not respond). Preceded by seconds of
`no upload buffer` warnings (device instance lost).

So the project now has two clearly separated death modes:
1. **Streaming watchdog** (title suicide int3 at +0x2279daa): 7-10 min deaths in
   boot-20/22 during dense visible city; boot-24 never hit it — the cinematic and
   black-screen phases keep streaming throughput ahead of demand.
2. **Driver device removal** (the original 2GB-VRAM/8GB-RAM wall): what actually
   ends long runs. It is INDEPENDENT of the watchdog — even perfect streaming
   luck cannot dodge it. boot-24's record survival simply moved the wall later.

Implication: fighting the watchdog (texture/dstorage knobs) only helps until the
device-removal wall; the decisive missing datum is the DRED removal reason
(diag build pending). Note tension: raising VICTORY_TEXTURE_BUDGET_MB means more
GPU-memory pressure → device removal sooner; lowering it starves streaming →
watchdog sooner. The 2GB card sits exactly in the vice.

## boot-25: DRED armed but wrong death mode — watchdog struck first (2026-12-03)

boot-25 (diag build, VICTORY_D3D12_DRED=faults confirmed active in log: "crash tracing
on (device-removed data)") died at ~13 min in-world by the SAME watchdog int3 at
+0x2279daa — NOT device removal. The DRED capture only helps if a boot survives the
watchdog long enough to hit the GPU wall (like boot-24's lucky scene path did).

### The copy-churn bandwidth lead (from boot-25 copystat, diag build only)
In the final minutes the copy machinery was refreshing **2.7-3.6 GB per ~6s window**
(~500 MB/s sustained) — shadow-copy synchronization of host copies, with individual
regions of 30-56 MB/frame each. On a machine whose memory subsystem is already
collapsed by paging, this churn plausibly starves the actual asset streaming of
bandwidth — the mechanical chain to the watchdog's zero-resident tripwire.
Knobs seen in copystat comments so far: VICTORY_ROOT_TAILS, VICTORY_CARD_WINDOWS_LATE.
Open: identify what the giant 30-56MB/frame regions ARE (streaming buffers? upload
staging?) and what retention/copy policy knobs reduce the churn.

## boot-26 (2026-12-03) — first save-load boot: starvation stall forensics

Path: virtual-pad X button passed the corrupt-save menu (first time ever), prologue autosave (1%) created, "load saved game?" yes. Then black-screen load for 20 min until watchdog death at 09:02 UTC.

Measured stall dynamics (config STREAM_POOL_MB=1536, no eviction):
- texture upload queue: 8589 waiting @09:00:12 -> 9654 @09:00:46 -> 11956 @09:05 (+500/min growth)
- uploaded bytes FLAT at 632-633 MB the whole time - zero upload progress
- GPU copies 0.0 MB/frame, textures 0.0 ms/frame, 1 draw/frame at stable 30fps
- physical disk D: read rate 0 MB/s (confirmed via performance counter)
- texture memory: 2195 MB in use, only 138 MB free in blocks
- textures let go with slots under pressure (VICTORY_SLOT_EVICT): 0 - never once in project history
- xmem still active: 209 title views noted per 10 s (game kept requesting, nothing delivered)
- death: same watchdog int3 +0x2279daa, Breakpad 50 MB payload

Interpretation: texture memory fills during the prologue-load asset burst; with eviction never enabled nothing is ever freed; uploads block on no-room; the streaming pipeline starves to zero deliveries; watchdog fires. Consistent with boot-24's monotonic +42 MB/min card growth ending in device-removed at +319 MB over budget - same root cause, different wall.

KEY FINDING: VICTORY_SLOT_EVICT is opt-in (=1 exactly), default OFF (resource.rs slot_evict_settings). Auto-Tune.ps1 does NOT set it. In every boot so far textures could enter the card but never leave. boot-27 is the first test with SLOT_EVICT=1 plus the Auto-Tune weak-hardware set (pool 4608, bcpack SSD cache 10 GB, dstorage workers 2).

BCPACK CACHE finding: BcpackCache::from_env reads ONLY process env vars (VICTORY_BCPACK_CACHE_DIR / VICTORY_CACHE_DIR) - the victory.toml/env-file fallback in Config does NOT reach it. No boot before 27 ever had the cache: --set VICTORY_CACHE_DIR=... is required (it does set_var). Confirmed active in boot-27 log: "SSD stream cache (ZLIB+BCPack v2) ready".
