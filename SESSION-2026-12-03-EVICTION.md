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
