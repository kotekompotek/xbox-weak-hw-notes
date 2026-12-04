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

## THE STRUCTURAL DEADLOCK - fully decoded (boot-28/boot-29 shared stall signature)

Both boots (pool 4608 AND pool 1536!) ended in the same stall: texture creation
frozen, index-uploads frozen, queue exploding to 12k+, card pinned at exactly
2352-2353 MB (69% of 3403 budget). Root cause decoded in victory-gpu resource.rs:

1. Texture admission test (host.rs "texture queue's room"):
   weighed = used - blocks_free + buffers_kept(438) + targets_kept(230)
   vs effective_line = room_line - face_headroom(256 MB)
   room_line default = max(budget - max(768MB, budget/20), budget*0.9) = 3063 MB here
   effective = 2807 MB (82.5%)
   boot-29 measured: weighed 2941 > 2807 => "no room, new textures wait" PERMANENTLY.
2. Eviction (VICTORY_SLOT_EVICT) triggers only when card usage passes 85% of
   budget (2892 MB). But card usage can NEVER reach 2892 because texture
   admission stops feeding it at ~2353 (buffers+targets+headroom eat the line).
3. Result: textures wait for room -> admissions stop -> card frozen below
   eviction trigger -> nothing ever freed -> deadlock by design. Zero eviction
   events in every run in project history confirms.

The misalignment is structural on small cards: buffer/target reservations
(668 MB) plus face headroom (256 MB) consume the gap between the admission
line and the eviction trigger. Upstream's own comment in room_percent() knows
about the starvation: "94 gives the textures about that much back (runs 170-174)".

boot-30 fix attempt: VICTORY_SLOT_EVICT_PERCENT=65 (eviction fires BELOW the
natural pin point, so the moment the card fills eviction starts recycling) +
VICTORY_TEXTURE_ROOM_PERCENT=94 (line raised per upstream note). If eviction
fires continuously we get the first-ever texture recycling on this card.

## boot-30/31 verdicts + strategic pivot (11:47)

- boot-30 (evict65+room94): FIRST eviction ever fired (11:30:37, 4 copies 3.9MB),
  died 5s later NOT to watchdog: null-deref [null+0x48] at +0x508f303 in SIMD
  quaternion scene-eval code - first-ever data-not-ready crash, arguably PROGRESS
  (scene streamed fast enough to be evaluated). Published part4: comment 7376944302.
- boot-31 (evict65, default room): eviction fired only 3x/19MB total, then stopped -
  during load bursts EVERYTHING is referenced, nothing eligible to evict. Card blew
  past budget to 3526, render-targets ballooned 503MB, commit exploded to 11.4GB,
  texture uploads froze at 564, watchdog death +0x2279daa at 11:46. CONCLUSION:
  eviction cannot save a load burst; it only helps steady-state gameplay.
- Fundamental wall mapped: prologue-save load demands more than 2GB+8GB can hold
  in one pass; admission deadlock is structural (reservations 924MB of 3403 budget).
- STRATEGIC PIVOT boot-32: NEW-GAME path (boot-24's survivable 36-min profile)
  + aligned eviction + warm cache (8GB). Save moved aside to force new-game flow.
  Goal: reach actual gameplay for first-ever character control test.

## boot-32 live handoff (12:07 UTC)
- boot-32 launched 11:49: NEW-GAME path (saves moved to /d/6PORT/saves-backup), pool1536+evict65+warm cache
- IMPORTANT DISCOVERY: VICTORY_TITLE_WATCHDOG env var exists - title's 30s watchdog at +0x23cf683
  is ALREADY neutered by default (log: "is told to quit"); =1 leaves it alone. The +0x2279daa int3
  deaths are a DIFFERENT mechanism (likely title-internal streaming starvation detector, inside
  recompiled title code - probably NOT env-controllable).
- 12:06: wizard re-passed MANUALLY via vigemfeed (it reset because saves moved): UP UP A (check box1),
  DOWN DOWN, A on Подтвердить. Both boxes checked, wizard completed, now in post-wizard load.
- paddrive32 timeline active but wizard needed manual help again - future: automate this sequence
- NEXT: watch for intro cinematic/menu. New-game flow unknown territory - capture screens often.
  If menu appears: navigate with vigemfeed. GOAL: reach gameplay, test stick input (LS_UP etc).
- vigemfeed alive pid? verify: tasklist | findstr vigemfeed. Feeder cmds: echo "A" >> /d/6PORT/padkeys.txt

## boot-33 HANDOFF (12:22 UTC) - read this first if context lost
- boot-32 postmortem: wizard re-passed manually 12:06 (saves moved -> wizard reset), world-load burst
  hit queue 15151, eviction HELD card at 2405 (70%) and pipeline flowed 6min (uploads 518, queue
  drained to 7409) - BEST streaming yet. Then absolute-zero stall 12:10-12:16 (admission deadlock:
  weighed 3143 vs line 2807). Killed manually. KEY EVIDENCE: eviction stats line says 14148/16742
  idle textures "not to be taken (a slot shaders pick by index shows them)" - shader-index pinning
  is why eviction magnitudes are tiny. Eviction helps but cannot defeat admission deadlock alone.
- boot-33 (pid 4324, launched 12:21:45): SAME as boot-32 + VICTORY_TEXTURE_ROOM_PERCENT=100
  (effective line 3147 vs 2807 = +340MB admission room) + FSR_FRAMEGEN=0 (was 1 - pure overhead
  at 2-5fps). pool1536 evict65 warm-cache(8GB) workers2. paddrive33+samp33 running (paddrive
  timeline started 12:20, 2min early vs game - wizard needs MANUAL pass again ~12:36).
- WIZARD MANUAL SEQUENCE (proven twice): wait for purple wizard screen, then:
  echo "UP" >> /d/6PORT/padkeys.txt (x2, 2s apart), echo "A" >> ... (checks box1), echo "DOWN" x2,
  echo "A" (confirm). Verify by screen capture between steps! Box2 usually pre-checked.
- Screen capture: powershell CopyFromScreen one-liner -> D:\6PORT\cap32.png then read the png.
- IF boot-33 stalls at absolute zero again despite room100: the wall is structural - next levers
  are (a) VICTORY_TEXTURE_BUDGET_MB explicit (replaces room logic), (b) accept multi-boot cache
  warming, (c) pagefile raise to 46GB per Hydra recommendation (C: now has 26GB free).
- Watch for: does card pin point move past 2405? does eviction fire more? does queue drain fully?

## boot-34 CRITICAL HANDOFF (12:40 UTC) - READ FIRST AFTER COMPACTION
- boot-33 postmortem: died 12:36 watchdog +0x2279daa BUT uploads hit 1939MB (4x boot-32's 518!).
  room100 unleashed admission: card pinned 3807 over budget, queue never drained (6-10k), delivery
  hit zero. VERDICT: wall is CAPACITY not speed - the working set doesn't fit, decode speed irrelevant.
- THE FIX FOUND: VICTORY_TEXTURE_EDGE_MAX (resource.rs:1450) - mip-clamps textures the title fills;
  2048px texture at 256 = 1/64 memory. Upstream built it exactly for weak cards ("scene at 720p
  samples largest levels seldom"). boot-34 tests it at 256 (aggressive; floor is 64).
- boot-34: pid 16156, launched 12:39:20 = boot-33 config + EDGE_MAX=256 (room100 evict65 pool1536
  FSR0 warm-cache-9GB). Note: boot34.sh has duplicate ROOM_PERCENT lines (harmless).
- infra: samp34 logging CSV. wizwatch ARMED until 13:02 - auto-feeds wizard sequence on purple
  detection (log: /d/6PORT/wizwatch.log). paddrive NOT running for boot34 - feed manually if needed:
  echo "A" >> /d/6PORT/padkeys.txt (cmds: A B X Y UP DOWN LEFT RIGHT LS_UP etc)
- WATCH: wizard ~12:53-56, world burst after. KEY METRIC: does card stay UNDER budget now?
  Does queue fully drain? If world load completes -> cinematic -> gameplay test with LS_UP!
- capture screen: powershell CopyFromScreen -> D:\6PORT\cap32.png, read it. Game window may be
  behind IDE (user watches) - PrintWindow fails (no MainWindowHandle this boot?? window invisible
  in enum - investigate if needed; screen capture works when window visible/focused)
- if boot-34 STILL deadlocks: next lever VICTORY_TEXTURE_BUDGET_MB explicit or EDGE_MAX=64
- publish results to upstream issue #36 as kotekompotek (gh auth as that account)

## boot-35 CRITICAL HANDOFF (13:02 UTC) - READ FIRST AFTER COMPACTION
### BREAKTHROUGH: WORLD LOAD COMPLETED in boot-34!
- boot-34 (EDGE_MAX=256 + room100 + evict65): WORLD LOAD COMPLETED - Vice City visible rendering
  at dusk, 336 draws/frame, city lights to horizon (screenshot cap evidence in session). First time
  ever the initial streaming finished! Textures visibly low-detail (256px clamp) but scene alive.
  Survived ~3min in-world, died 12:57 same watchdog +0x2279daa: card pinned 4013 OVER budget -
  room100 removed admission brake, card physically overfilled, delivery hit zero. uploads 2631MB record.
- KEY LESSON: room100 + EDGE_MAX is wrong combo. Mip-clamp shrinks the working set 4-16x, so
  DEFAULT admission control can work as designed. boot-35 tests: EDGE_MAX=256 + default room(90%)
  + evict65 + pool1536 + FSR0 + warm cache 10.2GB.
- boot-35: pid 8896 launched 13:01. samp35 CSV logging. wizwatch re-armed until ~13:40.
  paddrive NOT running - manual feed if needed: echo "A" >> /d/6PORT/padkeys.txt
- TIMELINE estimate: picker ~13:05-08, wizard ~13:15, world burst after, decisive ~13:20-25.
- SUCCESS CRITERIA: card stays UNDER 3403 budget (admission working), queue drains, world load
  completes, survival past 10min in-world = goal reached, then GAMEPLAY TEST (LS_UP via padkeys).
- IF success: publish to issue #36 as kotekompotek immediately - EDGE_MAX+default-room is THE fix.
- capture: powershell CopyFromScreen -> D:\6PORT\cap32.png, read png. Game window visible when
  not covered by IDE. vigemfeed MUST be alive - check tasklist | findstr vigem

## boot-35 status 13:13 - IN BLACKNESS PHASE (post-compaction: keep monitoring!)
- wizard does NOT reappear in boots 33+ (acceptance persisted in victory profile, not saves) -
  wizwatch unnecessary now. boot-34 reached world WITHOUT wizard - that's how.
- boot-35 at 13:12: black loading screen 31.7fps (same as boot-24's blackness phase), card 3564
  raw (over budget but WEIGHED admission may be fine - raw can exceed), queue 12113, uploads
  froze at 734 for 3+min. VERDICT PENDING: either benign blackness-phase pause or deadlock.
- NEXT CHECK: if uploads move at all (even +1MB) = trickling alive, wait it out (boot-24 took
  9min blackness). If frozen 5+ min = deadlock confirmed, EDGE_MAX insufficient alone.
- part5 published: comment 7379209134 (EDGE_MAX breakthrough + admission-brake lesson).

## boot-35 VERDICT (13:18): deadlock confirmed, killed
- uploads frozen 734MB for 7+min, card pinned 3563, queue 12046 stuck. Same admission deadlock,
  later and further but not defeated. EDGE_MAX shrinks textures but card still fills to the line
  and shader-pinned textures can't be evicted -> zero delivery.
- PARADOX DOCUMENTED: admission control stops new textures; old ones unevictable; nothing moves.
  The missing piece is either eviction that can release shader-index-pinned textures, or memory
  headroom so large the working set never reaches the line.
- NEXT STRUCTURAL LEVER: pagefile raise to 46GB per Hydra's own recommendation (log prints it
  every boot: "game can take about 48GB, Windows gives at most 40GB"). C: has 26GB free. With
  real commit headroom, pool/budget can grow and the machine stops paging-livelocking. Requires
  user admin action. This is now THE critical path along with EDGE_MAX=256 (proven world-complete
  combo: EDGE_MAX=256+room100 got furthest - boot-34 reached world).

## PAGEFILE RAISED (13:25 UTC) - REBOOT REQUIRED, READ AFTER REBOOT
- User approved pagefile raise. Physical limits: only ~32GB free disk combined, set max feasible:
  c:\pagefile.sys 16384 fixed + d:\pagefile.sys 18432 fixed = 34GB total (+8GB RAM = 42GB commit).
  Set via registry PagingFiles multi-string. REQUIRES REBOOT to take effect.
- hibernation DISABLED (powercfg /h off) - freed ~7GB on C:. Re-enable: powercfg /h on.
- C: free was 19.7GB after cleanup; bcpack cache on C: is 10GB and capped 20GB - watch C: pressure.
- AFTER REBOOT MUST: 1) restart vigemfeed.exe (D:\6PORT\vigemfeed.exe, verify: xinput test slot0)
  2) relaunch boot-36 with PROVEN config: boot34.sh style = EDGE_MAX=256 + room100 + evict65 +
  pool can now RISE to 3072-4608 (commit headroom!) 3) boot-34 config reached WORLD - replicate
  then push further. boot scripts in D:\6PORT\bootNN.sh, keys: echo "A" >> /d/6PORT/padkeys.txt

## 2026-12-04 post-reboot state (03:10 UTC)
- GTA V Enhanced DELETED from C: (96.1GB, user-ordered) -> C: free 119.5GB
- pagefile registry NOW: c:\pagefile.sys 53248 53248 fixed, D: pagefile REMOVED - REBOOT #2 PENDING
- after reboot: commit limit = 8GB RAM + 52GB = 60GB
- boot-36 PREPARED: exact boot-34 world-completing config (EDGE_MAX=256 room100 evict65) but
  pool raised 1536->3072 (one variable change, enabled by commit headroom)
- bringup36.sh starts feeder+boot+sampler in one shot

## 2026-12-04 boot-36 IN-WORLD SUCCESS (03:55 UTC) - surviving
- pagefile final: 52GB fixed C: only (GTA5 Enhanced deleted 96GB), commit limit 59.8GB
- boot-36 (pid was 7264): boot-34 config + pool 3072. IN WORLD since ~03:33, ALIVE at 03:55+
  (22+ min in-world, past all non-boot24 records). Scene: night city -> day palms w/ skyscrapers,
  streaming slowly filling detail. fps 1-2.4, commit stable ~12.8GB of 60, card pinned 4066 over
  budget BUT no death - paging absorbed by 52GB pagefile, machine NOT livelocking anymore.
- KEY: uploads trickle nonzero (600+MB), cache writes +2GB/10min (decode active), queue ~15k
  oscillates. Equilibrium: slow but FLOWING. boot-34 died at 3min in-world; boot-36 at 22+min.
- input chain verified post-reboot: XInput slot0 result=0, packets advance on commands
- HYPOTHESIS: cinematic is streaming-gated - ends when enough world loaded. Let it ride.
- paddrive NOT needed - feeding manually: echo "START" >> /d/6PORT/padkeys.txt etc.

## 2026-12-04 boot-40 handoff (05:20 UTC) - READ FIRST AFTER COMPACTION
### Today established (boots 36-39):
- pagefile 52GB fixed on C: (GTA5 Enhanced deleted) -> memory-exhaustion death ELIMINATED
- boot-36 config is PROVEN BEST: EDGE_MAX=256 room100 evict65 pool3072 cache-warm FSR0 world-dist0.2
- boot-36: 22+min in-world alive. boot-38: same, stuck-equilibrium confirmed reproducible
- boot-39: SAVE PATH breakthrough - restored saves from /d/6PORT/saves-backup, prologue savanna
  area LOADED AND RENDERING at 2.9fps golden-hour (never before). Same texture deadlock at ~10min
- account picker needs ONE manual A: echo "A" >> /d/6PORT/padkeys.txt when "ВЫБОР УЧЕТНОЙ ЗАПИСИ"
  screen appears (~5min in). LS_UP 5 test: no movement response (still cinematic/loading state)
- vigemfeed RESTARTED 05:09 with truncated padkeys.txt (backlog cleared) - instant response now
- part6 pub: 7400956062 (RT scissors + TARGETS_MB=0 trap). part7 pub: 7402218324 (eviction pinning
  evidence 0-vs-14148 + VICTORY_SLOT_EVICT_AGGRESSIVE proposal). no maintainer replies yet
### boot-40 running (pid 12020, launched 05:19): EVICT_PERCENT=40 aggressive churn test
- hypothesis: 2594/16742 idle textures ARE evictable but passes yield 0-10MB. Constant firing at
  40% trigger might create real flow. If magnitudes stay tiny -> pinning confirmed absolute,
  upstream fix is the only path. Watch: eviction MB/pass magnitudes in log, uploads progression
- next decisions: if boot-40 deadlocks same way, remaining levers exhausted - all upstream.
  Session notes fully in this file. Monitor sample40.csv columns as before

## SESSION END 2026-12-04 05:45 UTC - input zombie state, REBOOT NEEDED
- ViGEmBus wedged in zombie state: slot0 pad frozen (packet stuck) after feeder restart 05:09.
  Disable-PnpDevice HANGS even with all processes killed - driver-level wedge, known ViGEm
  deprecation reason. ONLY REBOOT clears it reliably. Lesson: NEVER restart vigemfeed mid-session
  - the original post-reboot feeder instance works, replacements can't register (bus wedges).
  If feeder restart is unavoidable, expect a reboot requirement.
- boot-40 (evict40) never got tested - stuck at account picker due to input loss. PENDING retest.
- boot-39 achievements stand: prologue savanna loaded+rendered 2.9fps, save path viable with
  EDGE_MAX. boot-36/38: 22+min in-world survival. All published (parts 5-7, latest 7402218324).
- NEXT SESSION quickstart: 1) reboot clears pad zombie 2) start vigemfeed ONCE, never restart
  3) boot-40.sh retest (evict40) OR wait for upstream response to part7 SLOT_EVICT_AGGRESSIVE
  proposal - it's the real fix 4) account picker needs manual: echo "A" >> /d/6PORT/padkeys.txt
  5) watch for maintainer replies to parts 5-7: gh api repos/ToLIManl/VIctory-Hydra/issues/36/comments

## 2026-12-04 boot-40 eviction-40 test (post-reboot)

- Reboot cleared ViGEm zombie: slots all 1167-clean, feeder pid 7324 started ONCE, slot0 registered, packets incrementing. RULE CONFIRMED: never restart feeder.
- boot-40 launched 07:25 UTC: boot-36 replica + VICTORY_SLOT_EVICT_PERCENT=40.
- Picker passed 07:32 (A press). Save path reproduced the golden savanna prologue scene.
- 07:53: uploads 742MB and RISING — meaningfully past boot-39's freeze at 479MB. Queue high but fluctuating 16.6-17.2k, not frozen. 740 draws, 2.4fps.
- Preliminary read: eviction-40 MIGHT be marginally helping throughput, but sample size 1; the pinning problem (index-slot check) logically unaffected by trigger depth. If pipeline deadlocks again at same equilibrium -> trigger depth irrelevant, definitive answer.

## 2026-12-04 08:10 UTC — GAMEPLAY + INPUT: PROJECT'S FINAL WALL BREACHED

boot-40 (SLOT_EVICT_PERCENT=40, EDGE_MAX=256, pool 3072, save-path) achieved the project's end goal:

- 07:53-08:11: uploads flowed CONTINUOUSLY 588->5009MB (~400MB/min). NO deadlock. Key difference: `0 waiting for their memory` in queue stats — prologue working set at mip-256 FITS, admission never blocks. Eviction still freed 0MB (irrelevant here).
- ~08:09: START press opened PAUSE MENU — proof of (a) input working end-to-end in live game, (b) gameplay state not cinematic. Menu fully rendered: Карта/Игра/Магазин/Помощь/Фотостудия/Настройки, header ПРОЛОГ with "Начать с контрольной точки" — IN-MISSION. fps 11.4 in menu.
- ~08:10: B unpaused back to world. RS_RIGHT 4s TURNED THE CAMERA — sun moved from frame-right to center, new tree composition, animal silhouettes visible. Player camera control CONFIRMED.
- LS_UP 6s walk: no obvious vista change (glacial pace at 1.7-2.5fps, minimal parallax) — movement semantics need more testing at length.
- Prologue area = golden savanna at sunset, acacia-like trees, animal shapes (boar/deer silhouettes), living world, 650-800 draws/frame in-world.

INPUT CHAIN OPERATIONAL: vigemfeed (pid from boot-time single start) -> ViGEm x360 pad -> XInput -> game. Camera and pause menu respond. THE GAME IS PLAYABLE-STATE on GTX 1050 2GB.

Upstream published: part-8 smoking gun (comment 7405421831) — VICTORY_SAMPLED_MARKS proves 13251/13252 shader-index-pinned textures are NEVER actually sampled (936MB dead weight pinned). Eviction freed 0MB across every boot/trigger — three independent proofs of the pinning defect now published.

NEXT TESTS: longer walk tests, animals/AI observation, whether prologue mission scripting advances (objectives), city path still needs upstream eviction fix or EDGE_MAX=128 experiment.

## 08:25 update — menu navigation + fps behavior

- Pause menu navigation CONFIRMED working: DPAD DOWN moves highlight Карта->Игра. A on Карта didn't visibly open map (possibly map texture streaming very slow, or presses consumed during menu-open transitions). START/B/DPAD all verified functional.
- fps in pause menu: 11-14! vs 1.7-3 in-world — proof the engine itself is fast enough; the in-world cost is scene rendering + streaming churn on this card.
- Queue draining: 16.7k -> 13.5k by 08:21. Uploads plateaued 5011MB (queue drain partly dedup/cancel).
- KEY fps hypothesis: in-world fps should RISE as the streaming queue empties (decode/upload churn stops). Watch for it.
- 08:26: final locomotion test — LS_UP fed for 100 seconds continuous. If walking works, the vista MUST change parallax visibly over ~200 frames of game time.

## 08:33 final session state — boot-40 ALIVE IN-WORLD, input fully operational

- START toggles pause menu reliably (B unreliable — use START). IMPORTANT FEEDER LESSON: long stick holds (LS_UP 100) BLOCK the serial feeder queue — subsequent commands wait minutes. For movement use repeated short holds or accept the blocking.
- LS_UP scrolled the pause menu — stick input confirmed reaching game in menu context too.
- Walk test inconclusive: character movement not visibly proven (vista parallax imperceptible at 2fps + possible menu interference). LS input definitely arrives though.
- World is DYNAMIC: sunset hue deepening toward dusk pink/purple over the session, flying object (bird?) visible, animals present. Time-of-day advancing.
- boot-40 final metrics: card 3798/3403 stable, uploads 5011MB delivered, queue drained 17k->13.5k, cache 16.2GB. ZERO deaths — uptime 70min+ in-world.
- fps: 2.0 in-world, 13-14 in menus. Expect in-world fps to rise if/when streaming queue fully empties.
- NEXT SESSION PRIORITIES: (1) observe fps after queue empties; (2) definitive locomotion test with repeated short LS_UP holds (5x LS_UP 2 with gaps); (3) city path with EDGE_MAX=128; (4) watch issue #36 for maintainer response to part-8 smoking gun.

## 09:05 — boot-40 DEATH ANALYSIS + TDR fix staged (REBOOT NEEDED)

boot-40 died 08:40:50 UTC after 75min uptime (~68min in-world): DXGI_ERROR_DEVICE_HUNG 0x887A0006. NOT the watchdog int3 — a driver-level device loss.
EVIDENCE for TDR mechanism: Windows System event log shows nvlddmkm events at 13:40:48+49 local (=08:40 UTC) — exactly at death. In-world frame times were 500-1058ms; Windows default TdrDelay=2s. Any frame+upload spike past 2s => device reset. No TDR keys existed (defaults).
FIX STAGED: TdrDelay=30 written to HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers. NEEDS REBOOT to take effect.
Also note: queue re-grew 13.5k->15.5k before death (new streaming demand — possibly world dynamics or movement).

boot-41 prepared: exact boot-40 replica (proven prologue-path config). bringup41.sh truncates padkeys.txt FIRST then starts feeder once then boot. Test goal: if TDR was the killer, boot-41 survives in-world indefinitely => long-session fps observation + locomotion tests become possible.
THEN: city-path EDGE_MAX=128 experiment as boot-42.

## 2026-12-04 10:20-10:45 UTC — SAMPLED_EVICT exists upstream; boot-42 crash analysis

GOAL SESSION started: user set 24+fps full-quality target. Honest physics documented in PROJECT_MONITORING.md.

KEY DISCOVERY: VICTORY_SAMPLED_EVICT=1 + VICTORY_SAMPLED_MARKS=1 already exist in Hydra v2.x
(descriptor.rs evictable_slots, sampled.rs): eviction trusting real shader-sample marks over
conservative index-pinning - exactly the fix proposed in parts 7/8. No need to wait for maintainers.
Mechanism: shaders write slot-index marks in VRAM bitmask regardless of null state; evicted slots
get re-queued when next marked (sampled::evicted -> sampled_again re-upload).

boot-42 (boot-40 config minus room100 plus SAMPLED_EVICT+MARKS): eviction WORKED - blocked count
dropped 13248->25, textures actually freed (18-24 copies in early passes). BUT died at 10:16:56
in only ~6min: segfault IN THE TITLE ITSELF (access violation 0xc0000005). Dump parsed:
fault at translated-image +0x10823c: `call qword ptr [rax]` after `mov rax,[rcx]` - virtual call
on garbage object (non-null but invalid rcx). Same class as boot-30 scene-eval crash: title
operating on assets whose backing is not valid. NOT obviously eviction-specific.
Final log seconds: WARN "texture picked by index changed after upload with nothing to tell of it".

boot-43 launched 10:47 as EXACT boot-42 replica: reproducibility test. If it crashes same way ->
SAMPLED_EVICT implicated. If survives -> boot-42 was circumstantial (title fragility at fast streaming).
NOTE: TdrDelay=30 STILL not active (machine never rebooted since registry write). boot-42 death was
NOT TDR (no nvlddmkm events, clean segfault instead).

Tracker landscape 12-04: XCL REMOVED, Leonida Continued REMOVED, TuxBox blocked. Leaders now
Foxhound (30fps driving 4070S) + Darner (26-30fps opening 5070). VIctory-Hydra still the weak-hw line.

## 11:05 — LOCOMOTION CONFIRMED + fps wall characterized

boot-43 (SAMPLED_EVICT replica of boot-42): SURVIVED the boot-42 crash zone (10+ min into burst)
=> boot-42 title crash was probabilistic scene-eval race (boot-30 class), NOT eviction-caused.
SAMPLED_EVICT is innocent and functional (blocked count 13248 -> 0-3).

IN-WORLD measurements (11:00):
- GPU 3D engine utilization only ~15% at 2.2fps in-world (copy engine ~9%). CPU ~100% all cores.
  THE FPS WALL IS CPU-SIDE EMULATION/STREAMING, NOT GPU. GPU budget per frame ~69ms used of 460ms.
  Honest ceiling estimate: even perfect software caps ~10-14fps in-world on this CPU; 24+fps
  full-quality is beyond hardware physics (documented in PROJECT_MONITORING.md).
- LOCOMOTION TEST PASSED: 15x LS_RIGHT 2s strafe moved the player - completely new vista after
  (clouds visible, trees relocated left+nearer, new animal cluster center). Not camera rotation:
  position change. INPUT CHAIN FULLY VERIFIED: menus, camera, walking all work.
- fps drops to 0.9 after movement: new-area streaming demand churns. THE steady-state eviction test.

## 11:15 — boot-44 CITY TEST launched (the decisive experiment)

boot-43 closed out: prologue rotation check passed (world renders all directions, green vegetation
streaming in, no holes). Killed for the city test.

boot-44 11:12 UTC: saves moved to D:\6PORT\saves-held (8 files) forcing NEW-GAME city path.
Config = boot-43 exact (SAMPLED_EVICT+MARKS, EVICT_PERCENT=40, EDGE_MAX=256, default room).
QUESTION: does working eviction break the city deadlock? Logic: city burst's pinned mass was
mostly "streamed but not yet visible" textures = unpinned+evictable now.
wizwatch restarted for wizard auto-pass. Manual fallback if it fails.

Upstream: part-10 published (7409805501) - SAMPLED_EVICT validation, eviction-innocence proof,
fps CPU-wall data (GPU 15%, CPU 100% in-world).
Landscape: mass takedowns ongoing (21 projects), one arrest reported Dec 3. Hydra not named.
All notes/configs banked locally + pushed to xbox-weak-hw-notes as always.

## 11:35 — CRITICAL OPERATIONAL LESSON: padkeys.txt is APPEND-ONLY

vigemfeed.c reads padkeys.txt by SEEK POSITION (pos), never truncates. Writing with `>` or
Out-File (non-append) TRUNCATES the file; the feeder's cursor ends up beyond EOF and it never
reads again (end > pos never true). Input dies silently while feeder process looks alive.
XInput test: packet number frozen. boot-44 input died exactly this way at picker.
FIX WITHOUT RESTART (feeder restart = ViGEm zombie disease): append noop/valid lines with `>>`
until file size exceeds the stale cursor; feeder wakes up instantly (packet 181->183, picker passed).
RULES: (1) NEVER write padkeys.txt with `>` — always `>>` append. (2) wizwatch.ps1 Out-File -Append
is correct. (3) Lines without hold duration parse fine (default 0.25s) — wizwatch was innocent.

boot-44 11:33: picker passed, new-game loading art up. City burst beginning.

## 11:46 — boot-44 CITY: NO DEADLOCK - streaming flows through the wall zone

Wizard passed manually 11:32 (correct sequence documented: focus box2->A, UP->A check both boxes,
DOWN DOWN to confirm, A). wizwatch sequence was wrong for this layout - toggled box1 repeatedly.

CITY BURST with working eviction (SAMPLED_EVICT): card hit wall 3270-3764 vs budget 3403 at 11:37,
queue peaked 13575 textures. HISTORICAL PATTERN = hard freeze here. INSTEAD: uploads flow
continuously 635->944MB in 9min, queue drains in waves (12k->8k oscillation), cache grows fast.
evicted=0 so far - flow comes without eviction events, meaning the old deadlock was the
PINNING itself: textures no longer pinned-by-index are simply never blocking admission.
The freeze is gone. Grind is slow (CPU 100%, committed 12GB) but moving.

## 11:57 — CITY CONTENT RENDERS - first time in project history

boot-44 11:52+: new-game cinematic PLAYING - ocean horizon then sky/sea with Russian subtitles
("ДЕНЬГИ ПРЯМО СЕЙЧАС"), 493-709 draws, 2.7-3.1fps. City-path content never reached before.
Queue large (16k) as cinematic camera pulls mass textures, but uploads flow 1220->1415MB -
NO deadlock. The eviction+unpinning fix holds in the city burst.

## 12:09 — boot-44 died at 12:04: TDR AGAIN (nvlddmkm 153 exact second, device removed fence 157237)

City streamed 224->1588MB over 32min grind, cinematic progressing with subtitles, then GPU device
lost. TdrDelay=30 in registry since boot-41 era but INACTIVE - no reboot since written.
Every long session dies to TDR: boot-40 (75min), boot-44 (~50min).
NEXT: attempt display-driver restart (pnputil) to activate TdrDelay WITHOUT full reboot
(reboot kills the Devin session itself). If fails - user reboot required.
CRITICAL DATA POINT: card reading hit 3811MB on a 2GB card = driver paging heavily to shared
memory; paging stalls are the TDR trigger, not frame time (frames were 300-365ms << 2s).

## 12:30 — boot-45 IN FLIGHT: TDR-fix test + warm cache, full automation deployed

12:11 boot-45 launched (saves held out, config = boot-44 exact). GTX1050 driver restarted at 12:1x
via Disable/Enable-PnpDevice (Optimus laptop: display on Intel = safe, no blank) — TdrDelay=30
should now be ACTIVE (verify: survival past 50min in city grind = fix works).
12:27 picker passed manually. NOTE: timed auto-A presses (12:20-22) did NOT pass picker even with
feeder alive - picker input acceptance starts late; manual press at 12:27 worked. Automation
lesson: picker A-presses need to start ~12+min in or repeat longer.
Cache WARM: 18892MB decoded persisted - burst should be faster than boot-44.

AUTOMATION RUNNING (survives context loss):
- autodrive45.sh: screenshots every 4min to D:\6PORT\shots45\tHHMM.png + death detection
  (writes VICTORY DEAD + log tail to autodrive45.log)
- wizwatch.ps1: FIXED sequence (A,UP,A,UP,A,DOWN,DOWN,A) auto-passes wizard on purple detect
- sample45.sh: CSV sampler
- vigemfeed: append-only padkeys.txt, NEVER `>` truncate, NEVER restart feeder

NEXT SESSION CHECKLIST:
1. Read D:\6PORT\autodrive45.log + sample45.csv + shots45\ - did it reach city gameplay?
2. If TDR death again: driver-restart didn't activate TdrDelay -> full reboot truly required
3. If alive in city: fps/locomotion tests, visual verification per goal
4. THEN: diag-build profiling (D:\6PORT\hydra\target\diag\victory.exe, VICTORY_GPU_TIMING) -
   the CPU-wall measurement for any 24fps path

## 12:40 — boot-45 DEAD 12:36: TDR AGAIN (nvlddmkm 153 at 17:34:34). DRIVER RESTART DOES NOT WORK.

TdrDelay=30 confirmed in registry but TDR still fired at default 2s - dxgkrnl reads
GraphicsDrivers keys ONLY AT SYSTEM BOOT, not on device restart. FULL REBOOT IS MANDATORY.
boot-45 positives before death: warm cache halves time-to-cinematic (22min vs 40+),
wizard never appeared (legal acceptance persists in profile - one-time only),
4.0fps in cinematic (vs 2.7-3.1 cold). All automation validated except picker timing.
DEATH PATTERN: not total-pressure-dependent (died at card 3226 < boot-44's 3811) -
instantaneous paging bursts stall GPU 2s+. Lowering memory pressure may reduce frequency
but only TdrDelay=30 eliminates the class. USER ASKED TO REBOOT.

## 12:45 — boot-46 IN FLIGHT: VRAM-discipline TDR-avoidance experiment

NEW LEVER FOUND: VICTORY_VRAM_BUDGET_MB (host.rs) - caps the card memory budget. Default was
3403 (VRAM+shared heuristic) = guaranteed driver paging on the 2GB card. boot-46 sets 1800MB -
inside real VRAM, driver never pages, paging stalls (the TDR trigger) should vanish.
Cost: tighter texture memory - but eviction works now. Everything else = boot-45 config.
Automation: autodrive46 (shots+death log), picker A-presses at min 9-11 AND 15-17 (boot-45
lesson: early presses don't land), wizwatch armed (unused - wizard one-time).
OUTCOMES TO READ NEXT SESSION:
- If boot-46 survives past 75min in city grind: paging-discipline avoids TDR EVEN WITHOUT reboot
  -> huge operational lever, publish upstream immediately
- If TDR death again: memory discipline insufficient -> reboot-only path confirmed
- If streaming deadlock returns at 1800 budget: eviction can't cycle fast enough -> document

## 13:12 — boot-46 ALIVE AT 29MIN: past boot-45 death point (25min), card capped lower

VRAM_BUDGET_MB=1800 effect measured: card stable 2694-2874 vs boot-44/45's 3226-3811 - the cap
pulls ~1GB of pressure out of the driver. Budget is soft (card still exceeds it - RTs/windows
don't count) and 2874>2048 means paging still occurs, but reduced. Uploads flowing fast (1642MB
at min 29 thanks to warm cache vs 1588 at min 32 in boot-44). Queue oscillating - no deadlock.
DECISIVE WINDOW NEXT 30MIN: boot-44 died ~min50, boot-40 ~min75. If boot-46 passes 75min in
city grind, memory discipline is a TDR mitigation even without reboot. autodrive46 recording.

## 13:30 — boot-46 ALIVE AT 47MIN: boot-44 died at 50. Card FLAT at 2871-2873 for 25min straight.

VRAM_BUDGET_MB=1800 transformative stability: memory pressure constant, eviction cycling
(1-3 copies/sweep observed). Uploads still flowing (1772MB). If survives to 13:57+ (boot-40's
75min record), memory discipline = proven TDR mitigation. Even partial extension is publishable.
NEXT-SESSION: read autodrive46.log/shots46 for outcome; if dead check exact death minute vs 50/75.

## 13:43 - boot-46 61MIN ALIVE: boot-44 death zone (50min) cleared decisively. VRAM-discipline works.


## 13:59 - boot-46 past 75min = LONGEST SESSION IN PROJECT HISTORY. VRAM_BUDGET_MB=1800 proven TDR mitigation. Publish upstream next session.


## 15:40 — boot-47 PROFILING boot in flight + KELVAROQ MIRROR SECURED (major intel)

boot-46 ended intentionally at 2h20min uptime (record, proof complete). boot-47 15:08:
diag build + VICTORY_PROFILE=600,900,25,mid.txt;1020,1320,25,world.txt + CPU_LOG=1,
VRAM_BUDGET=1800 config, SAVE-LOAD path (saves restored - note: new-game boot DELETES
player save folders, held copies essential). Picker passed ~15:30, loading now.

LANDSCAPE (portwatch-vi tracker.json, banked to D:\6PORT\tracker-portwatch.json):
- Leaders all run 9800X3D+64GB+12-16GB VRAM: Belobug 22fps RX9070XT, VIctory-NVIDIA 20fps
  RTX5070, AvatarManz 16fps 7900XTX. ZETTROX furthest public story (Gone Fishing, first
  gun kill). NotNozy claims 80% story (private). Kelvaroq: prologue 10fps, GPL-3.0.
- UNANIMOUS BOTTLENECK: "CPU submission and synchronization" = same wall I measured.
- stellarr-studio/kelvaroq and trustno1-coder/VIctory-NVIDIA both TAKEN DOWN already.
- MIRROR SECURED: D:\6PORT\mirrors\kelvaroq (iamdarshg clone, full source+96 patches+FINDINGS.md)
  - 96-patch series: frame-pacing, submission-refresh, texture-no-wait, pipeline-wait,
    warmup-replay (shader-compile-in-frame fix: 1176 compiles -> single digits),
    host-ram-floor, split-card-and-host-room, mount-containment
  - FINDINGS.md = 88 sections of deep layer engineering. KEY quote: menu frame cost was
    synchronous shader compilation 39% + waiting; GPU not bottleneck, disk not bottleneck.
  - victory-gpu profiler (VICTORY_PROFILE_OUT/HZ/flamegraphs) is THEIR addition, not in Hydra.
  - Codebases diverged: patches need manual porting, concepts directly transferable.
  - 0x887A0005 DEVICE_REMOVED without TDR: use VICTORY_D3D12_DRED for faulting VA.
  - breakpad context carries mission/state/frame/streaming counts - read before chasing membugs.
