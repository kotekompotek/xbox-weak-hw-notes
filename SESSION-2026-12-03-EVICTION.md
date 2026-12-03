# Session 2026-12-03 (continued) — the eviction discovery + boot-27

## Chain of findings this morning (UTC)

1. boot-26 (first save-load in project history, virtual pad X button): prologue
   autosave load stalled - texture queue +500 waiting/min, uploads flat at 632 MB,
   disk 0 MB/s, texture memory full, ZERO evictions ever. Watchdog death 09:02.
2. VICTORY_SLOT_EVICT is opt-in and OFF by default; no boot ever enabled it;
   Auto-Tune.ps1 does not set it either. Textures could enter the card but never
   leave => explains both death modes (stall-starvation watchdog AND the
   monotonic +42 MB/min device-removed growth of boot-24).
3. BCPack SSD stream cache never active in any boot: BcpackCache::from_env reads
   process env only (VICTORY_BCPACK_CACHE_DIR / VICTORY_CACHE_DIR); Config file
   fallback does not reach it. Activated in boot-27 via --set VICTORY_CACHE_DIR.
4. boot-27 launched 09:06: first boot with SLOT_EVICT=1, STREAM_POOL 4608,
   BCPACK_CACHE 10 GB on C: SSD, DSTORAGE_WORKERS=2, PIPELINE_WORKERS=2,
   CARD_WINDOWS_MB=1024, SWEEP_EVERY_MS=10000, COMMIT_FLOOR_MB=1024.
   Log confirms: "physical streaming pool budget (4608 MiB) Done" and
   "SSD stream cache (ZLIB+BCPack v2) ready".
5. paddrive27.sh feeds the virtual pad on the autosave-exists timeline.

## SYSTEM BUGCHECK during boot-27 (09:19 UTC) — forensic record

First BSOD in the machine's event history (zero prior 1001/bugcheck events,
zero WHEA). Bugcheck 0x7e SYSTEM_THREAD_EXCEPTION_NOT_HANDLED, exception code
0x80000003 (STATUS_BREAKPOINT) in kernel context at 0xfffff8050df452b3.
Minidump: C:\Windows\Minidump\120326-24625-01.dmp (1.4 MB, PAGEDU64 triage
format, no embedded MDMP stream, no plaintext .sys module names found).
MEMORY.DMP failed to write completely (disk full at the time, 25% only).

State at crash (from hydra-boot27.log, ends 09:18:05 mid-stats):
- commit FLAT 7909-7910 MB for minutes; card FLAT 2352/3403 MB (69%)
- SLOT_EVICT never triggered (needs 85% = 2892 MB) — eviction is NOT the cause
- texture queue 940 slots, 0 due; 1913 host copies since start
- xmem views still actively noted (453/10 s)
- log stops mid-line — instantaneous kernel death, no userspace warning

New-in-boot-27 variables vs all prior boots: SLOT_EVICT=1 (never fired),
pool 4608 (vs 1536), BCPack SSD cache first-ever-active, vigem pad feeding
through boot (but boot-26 fed for 40 min with no system crash).
User-mode code cannot bugcheck the kernel: culprit is necessarily a kernel
driver — nvlddmkm, ViGEmBus/xusb22, or kernel memory manager paths.

boot-28 = identical config with cache raised to 20 GB (C: had 26 GB free
after the reboot cleanup). Reproducibility test: same-spot crash =>
config-caused, bisect; clean run => one-off.

## boot-28 live analysis (10:28-launch, still alive at 11:01 - already past boot-26's load-death timer)

- Save-load path: no corrupt-save menu this time (save intact); loading arts
  persist into deep streaming - the prologue load happens behind the art rotation.
- Texture index-upload counter flat at 418 MB from ~10:49, queue 9484 waiting -
  BUT unlike boot-26 this is not a pipeline freeze: xmem view activity 2261/10s
  (10x boot-26's rate), cache write counter cumulative 51 GB at 10:57 (ring
  churn - hits 1000 but only 107 MiB served; sequential first-pass load has
  hit rate ~zero by construction, value comes on replays/re-requests).
- HDD read rate literally 0 MB/s at 10:58 while cache writes continue -
  data being served from memory-mapped archive pages already resident/standby,
  or cache-ring re-churn of the same blocks. Process committed 19.5 GB (!),
  resident only 2 GB, RAM free 347 MB - the machine is deep in paging.
- KEY INSIGHT: pool 4608 on an 8 GB box guarantees thrashing. The Auto-Tune
  value is tuned for "console-like" memory but here every decode fault may
  page to disk. A smaller-pool/residency-favoring experiment is queued as a
  future boot: streaming throughput on this machine may be paging-bound,
  not decode-bound or HDD-bound.
- Eviction: never triggered so far (card flat at 2352/3403 = 69% < 85% line).
  Texture-block-level fullness vs card-percent trigger mismatch noted in
  upstream comment 7375355268.
