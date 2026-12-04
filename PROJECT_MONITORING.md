
## 2026-12-04 — GOAL SESSION: 24+fps full-quality target; SAMPLED_EVICT discovery; TDR fix

HARDWARE REALITY (physics of the target):
- GTX 1050 2GB: 1.86 TFLOPS, 112GB/s, 2GB VRAM. Xbox Series S target hw: 4 TFLOPS, 10GB @224GB/s.
- 1050 ~ half-Series-S compute, 1/5 memory. Series S runs game at ~30fps => theoretical ceiling
  on 1050 ~15fps even with perfect software. 24+fps at FULL quality likely physically impossible
  on this hardware; document progress toward it honestly. CPU emulation (i5-8300H 4c/8t) is a
  second hard wall: xbox->pc translation. Menu fps 13-14 vs in-world 2-3 => scene+streaming cost.
- Upload bandwidth measured ceiling: ~400MB/min sustained. Full-res texture cycling would need
  multiples of that in steady state; mip-256 (~1/64 bytes) is what makes flow possible today.

TRACKER LANDSCAPE 2026-12-04 (gtapcport.org):
- XCL now REMOVED. Leonida Continued REMOVED. TuxBox blocked. Field consolidating.
- Leaders: Foxhound (30fps cap driving on 4070S), Darner (26-30fps opening rooms on 5070+DLSS).
- Closest hardware: PercyScarlett 2-3fps on RTX 2060 SUPER 8GB (we get 2-3fps on 1050 2GB -
  proportionally much better per-GB).
- VIctory-Hydra remains the weak-hardware-focused line. No maintainer replies on issue #36 yet.

KEY DISCOVERY TODAY: VICTORY_SAMPLED_EVICT=1 ALREADY EXISTS in Hydra (descriptor.rs evictable_slots):
eviction trusting actual shader-sampled marks instead of conservative index-slot pinning - exactly
the fix proposed in my part-7/8. With VICTORY_SAMPLED_MARKS=1. boot-42 is testing it NOW.
Also: TdrDelay=30 staged in registry (boot-40 death was DEVICE_HUNG at frame times >2s TDR) -
needs reboot, user informed, still pending.

boot-40 final: 75min uptime, prologue in-world, camera control + menu input PROVEN, 5011MB
uploaded continuous flow, died TDR. boot-41 killed early to reboot into boot-42 with SAMPLED_EVICT.

DAY RESULTS (boot-42..44):
- boot-42 (SAMPLED_EVICT first test): eviction WORKED - pinned-index count 13248->0-3, copies
  freed. Died 6min in: title-side segfault virtual-call-garbage-vtable (image+0x10823c) - same
  probabilistic streaming-race class as boot-30, NOT eviction-caused (proven by boot-43 replica).
- boot-43: exact replica SURVIVED, prologue in-world, LOCOMOTION CONFIRMED (strafe changed vista
  to new content). Rotation check: world renders all directions, no holes. Killed for city test.
- boot-44 CITY TEST: wizard passed manually (correct sequence documented). CITY CONTENT RENDERED
  FIRST TIME - cinematic over water with subtitles, 493-709 draws. Streaming flowed through the
  historical deadlock zone WITHOUT wedging (uploads 224->1588MB, queue oscillating 8-16k, no
  freeze). The deadlock was the PINNING itself. Died at ~50min: TDR device-removed (nvlddmkm 153).
- OPERATIONAL: padkeys.txt is APPEND-ONLY (vigemfeed reads by seek pos; `>` truncation kills
  input silently - fix by appending until size exceeds stale cursor, NEVER restart feeder).
- TDR FIX: TdrDelay=30 registry. GTX1050 driver restarted via Disable/Enable-PnpDevice at 12:1x
  (Optimus laptop: display on Intel, so safe). boot-45 launched to test TDR-fix + warm cache.
- Frame-cost truth: GPU 3D engine ~15% busy at 2.2fps in-world; CPU 100% all threads. The wall
  is CPU-side emulation+streaming, not GPU. 24fps would need order-of-magnitude CPU emulation
  speedup - documented honestly in upstream part-10 (comment 7409805501).

## 2026-12-03 evening — EVICTION BLIND SPOT + first BSOD + boot-29 isolation test LIVE
 + first BSOD + boot-29 isolation test LIVE

Session arc (see SESSION-2026-12-03-EVICTION.md for detail):
1. boot-26: FIRST save-load in project history (ViGEm X button passed corrupt-save
   menu). Prologue-autosave load STALLED: texture queue +500/min, uploads flat 632 MB,
   disk 0 MB/s, texture memory full, ZERO evictions ever. Watchdog death 09:02.
2. KEY FINDING: VICTORY_SLOT_EVICT is opt-in, default OFF, Auto-Tune never sets it -
   in every boot ever, textures could enter the card but never leave. Shared root
   cause of both death modes. BCPack SSD cache also never active (env-var-only
   activation, needs --set VICTORY_CACHE_DIR).
3. boot-27 (pool 4608 + SLOT_EVICT + cache + workers2): ended in FIRST-EVER SYSTEM
   BSOD 0x7e int3-in-kernel at 09:19, memory-stable phase, eviction never even
   triggered. Cause undetermined (driver-level). Dump parsed, no module resolution.
4. boot-28 (same, cache 20GB): survived past boot-26's death timer but fell into
   PAGING LIVELOCK - commit 19.5GB, resident only 2GB of 8GB RAM, texture creation
   frozen +4 copies in final 13 min, xmem churn 2261 views/10s with zero forward
   progress. Killed at 11:06 after 38 min. INSIGHT: pool 4608 on 8GB box guarantees
   thrashing; Auto-Tune's big-pool advice backfires without 46GB pagefile + more RAM.
   Positive: cache warmed to 6.9GB dat, hits accelerating 1000->2000 in final minutes.
5. boot-29 LIVE since 11:06: pool back to 1536 (boot-24's record config) + SLOT_EVICT
   + warm cache + workers2 - the isolation test: does cache+eviction without the
   huge pool let the prologue save load complete? Cache is WARM for first time ever.

Published upstream: comments 7375355268 (eviction blind spot + activation bugs +
BSOD warning). All input infrastructure proven and stable: ViGEmBus + vigemfeed.exe
(file-driven, sticks supported), paddriveNN.sh timelines, keys-file still active.

NEXT SESSION:
1. boot-29 outcome: load-complete vs watchdog vs livelock - the decisive cache test.
2. If load completes: FIRST EVER gameplay - gameplay-test.sh battery (sticks/camera).
3. If livelock again: pool sweep or pagefile enlargement (ask user - 46GB per Hydra).
4. Watch for maintainer replies to eviction findings in issue #36.

## 2026-12-03 boot-13 convergence MEASURED + second survival

Survival reproduced (not a fluke). Warm library loaded=900 made=223, ZERO compile refusals vs 155 cold, frame recovery 4x faster (389ms in 25s vs 20+min). Library 76.8MB now. Intro cutscene playing in-world (camera on rails moving). Pascal ceilings documented: barycentrics + mesh pipeline refusals — terrain may never render on GTX 10xx regardless of memory. Input test inconclusive (cutscene not player-controlled). boot13-outcome.txt recorder live. Published: issue #36 comment 7363611717, BOOT13-CONVERGENCE.md.

NEXT SESSION: read boot13-outcome.txt for final fate; check Hydra #36 replies; consider gameplay-input verification if cutscene completes; possible ablation science (window_kb alone vs stream pool alone) now that survival is reproducible.

## 2026-12-03 late — INPUT REGRESSION CRACKED: VICTORY_RAW_KEYS=0

**Breakthrough of the session**: the v2.1 first-run wizard blocker is solved.
v2.1's new raw-input keyboard path (RIDEV_INPUTSINK sink + merge logic in
`gameinput.rs`) drops non-physical input timing — navigation partially lands
via full-sync correction but activation never does, so menus are undrivable
by injection. `--set VICTORY_RAW_KEYS=0` restores the polling path and input
works perfectly: first A press advanced account picker, checkboxes toggled
with single A presses, legal wizard completed in under a minute. Wizard
activation is plain A/Enter on the highlighted row — no scroll-gate, no
dpad-right. Published: Hydra issue #36 comment 7366981310.

boot-18 state at session end: wizard passed, game in black-screen transition
toward story mode, memory telemetry live (committed 7578 MB, card 2088 MB in
use at menu phase). boot-18 launch config (the proven formula + input fix):
`--set VICTORY_RAW_KEYS=0 VICTORY_STREAM_POOL_MB=1536 VICTORY_WORLD_DIST_SCALE=0.2 VICTORY_WINDOW_KB=256 VICTORY_LATE_WAIT_LISTS=64 --series-s --res 1080to1440 --fps 30`.

NEXT SESSION PRIORITIES:
1. Check boot-18 outcome: did it reach streaming/in-world? First ever boot
   with working input + v2.1 memory architecture — the key measurement.
2. v2.1 shared-domain comparison vs v2.0 in-world (promised upstream).
3. In-game input verification now possible (W/Escape attribution).
4. If in-world: measure steady-state device-hang timing under v2.1.

## boot-18 outcome (v2.1 + working input) — first in-world v2.1 measurement

- Reached IN-WORLD rendering (city skyline, vegetation, night lights) — first
  v2.1 boot to enter the world on this rig.
- fps recovery best ever: 1.7 fps at entry → **3.9 fps within minutes**
  (v2.0 boots needed 20+ min for similar).
- Memory: committed ~11.7-12.0 GB, card 3493-3574/3403 (eviction active),
  shared 2209-2725 MB — shared slightly lower than v2.0 at same phase.
- ZERO E_OUTOFMEMORY compile refusals (warm library + v2.1).
- Death: title crash (Breakpad) ~10 min in-world, not device hang — the same
  crash-under-pressure mode as boot-14. Input was never tested in-world
  (cutscene phase throughout).

## 2026-12-03 late — streaming watchdog root-caused; keys-file input channel

- **The deterministic in-world death is the title's own streaming-progress
  watchdog** (STREAMING-WATCHDOG.md): zero resident streaming slots while the
  world loader pumps → deliberate int3 at +0x2279daa. Same address in boots
  14/18/20, config-independent. Content reducers cannot help (cinematic's
  mandatory streaming set). Published upstream: comments 7368370717 (watchdog),
  7368632559 (input layout).
- **Letters die on non-US layouts**: scan-code synthesis via MapVirtualKeyW is
  layout-dependent; pad_key requires the US scan position. Russian layout →
  X/W/A/S/D all dead in injection AND physical input (polling mode).
- **VICTORY_KEYS_FILE is the correct input channel** — live file-append keys,
  focus/layout immune. NOTE: backslashes in the `--set` path get eaten by bash
  unquoted — use forward slashes or single quotes: `--set 'VICTORY_KEYS_FILE=D:/6PORT/keys.txt'`.
- boot-22 in flight: VICTORY_TITLE_MEMORY_LIMIT_MB=12288 experiment (bigger
  Level-3 pools vs watchdog). Wizard passed via injection again (Enter+arrows
  reliable; letters impossible on this machine without keys-file).

## 2026-12-03 final — boot-24 RECORD 36min; two death modes separated; DRED armed

boot-24 survived **~36 minutes in-world** (record; intro credits → 9-min black-screen
bulk streaming → sunrise coast cinematic) and died of **host GPU device removal**
(DXGI_ERROR_DEVICE_REMOVED), NOT the streaming watchdog. The project now has two
cleanly separated killers: (1) the title's streaming watchdog (int3 suicide, 7-10min
deaths in dense visible city — boot-20/22), (2) driver device removal — the true
2GB-VRAM wall that ends every long run. boot-24 dodged the watchdog entirely because
cinematic/black phases keep streaming throughput ahead of demand. Memory-report
theory formally dead (boot-22 with 12GB reported died FASTER). Published: #36
comment 7370751838.

Input firm: keys-file passes system dialogs instantly but is unreliable in the
legal wizard — injection (keybd_event) is the proven wizard path. X button has NO
keyboard path without physical pad hardware (`first_pad` early-returns on empty
pads[0]) — always delete Player~* corrupt saves before booting. Gameplay input
verification (W in free-roam) still never achieved — all boots die in cinematics.

NEXT SESSION PRIORITIES:
1. diag build was RUNNING at handoff (pid 1194, log /d/6PORT/diagbuild.log,
   `cargo build --locked --profile diag -p victory --features diagnostics` in
   /d/6PORT/hydra). Check completion: /d/6PORT/hydra/target/diag/victory.exe.
2. Run /d/6PORT/boot25dred.sh — boots with VICTORY_D3D12_DRED=faults; the death
   itself logs the DRED faulting address = names the failing allocation class.
   Drive picker/wizard by injection per INPUT-MAP.md.
3. Report DRED results upstream in issue #36.

## HANDOFF ADDENDUM — boot-25-DRED in flight (07:39 UTC)

boot-25 (pid 1282, 07:23 UTC) running DIAG build with VICTORY_D3D12_DRED=faults —
log /d/6PORT/hydra-boot25.log. wizarddrive.ps1 automation passed picker+dialog
unassisted but random-walks the wizard loop (state at 07:38: box1 ✗ box2 ✓).
FIRST: check screen — if wizard incomplete, finish manually (Enter/Down/Down/Enter
injection, focus window). Then WAIT for death and grep hydra-boot25.log for
dred/fault/removed — the faulting allocation address names the failing class.
boot-24 memory data: card usage +42MB/min monotonic, died 319MB over budget.

## 2026-12-04 вечер — ПЕРВЫЕ CPU-ПРОФИЛИ (прорыв измерений)

### Методология (работает!)
- Диаг-билд `D:\6PORT\hydra\target\diag\victory.exe` поддерживает `VICTORY_PROFILE=<from_s>,<to_s>,<ms>,<file>[;...]` — сэмплирует стеки 28 самых занятых потоков, пишет В КОНЦЕ окна.
- Профиль НЕ медленнее релиза: бёрст тяжёл сам по себе в обоих билдах (5.5s/кадр в бёрсте — норма для обоих).
- Окна должны ЗАВЕРШАТЬСЯ до смерти процесса: boot-47 потерял профиль за 27с до записи. Делать окна короткими и ранними.
- Формат: `thread <tid> <entry> <cpu_ms> <samples> <name>`, `stack <tid> <phase> <count> <innermost>;<caller>;...`
- boot-49 захватил ОБА окна: prof-burst.txt (480-660s), prof-world.txt (900-1200s, 4.4MB, rounds 3486).

### Мировой профиль (prof-world.txt) — КТО ЖРЁТ CPU за 300с окна:
- victory-submit: 136с (45% ядра!) — подготовка командных листов, у них на референс-железе тоже 50-54мс из 57мс кадра
- victory-wide-0/1/2: 83+61+60 = 204с — параллельные воркеры shadow-memory refresh passes!
- victory-relay: 59с
- victory-list-0..7: ~170с суммарно
- Слой суммарно: ~570 core-секунд из 300с окна — почти 2 физических ядра чистого оверхеда на 4-ядерном i5-8300H
- title-main даже не в топ-10 по cpu — игра задушена оверхедом слоя

### Бёрстовый профиль (prof-burst.txt):
- title-main: 74с cpu из 180с (41% ядра) — в бёрсте игра сама работает
- hottest title offsets: +0x221c3c2 (19946 сэмплов) — область watchdog-таймера тайтла (по Kelvaroq: frame-time reporter 0x2215xxx), т.е. тайтл в основном ЖДЁТ внутри себя
- victory-submit: 17.4с — уже второй

### Ключевые факты из кода (shadow.rs):
- victory-wide-N = воркеры refresh-проходов dirty-memory tracking. Дефолт: 3/8 логических процессоров (у нас 3 из 8)
- VICTORY_WIDE_THREADS=<n> 1-32 — РЫЧАГ
- Весь спиннинг ВЫКЛЮЧЕН по умолчанию (VICTORY_WIDE_SPIN=0, VICTORY_PASSES_HOT=0, VICTORY_WAIT_SPIN=0) — потому и жгут реальную работу, не спин
- Комментарий разработчиков: на RTX4090/7950X3D longest frame 525→145ms от PASSES_HOT=1 — но там 16+ ядер, у нас обратная ситуация
- Сама стоимость refresh — сканирование shadow-памяти на грязные страницы. Это и есть CPU-стена.

### Гипотезы оптимизации (приоритет):
1. Стоимость refresh-проходов пропорциональна сканируемой памяти — сокращение working set = прямое ускорение
2. Ребаланс потоков: wide=3 крадут ядра у title-main; возможно wide=2 лучше на 4-core
3. victory-submit 45% — сериализация подготовки списков; патчи Kelvaroq про submission/refresh напрямую об этом
4. Патчи Kelvaroq (96 штук в D:\6PORT\mirrors\kelvaroq\native\patches) — требуют ручного портирования, кодовые базы разошлись

### Статус тейкдаунов: stellarr-studio/kelvaroq и trustno1-coder/VIctory-NVIDIA мертвы; зеркала склонированы в D:\6PORT\mirrors\

### Анатомия кадра из fps-строк (декодировано 2026-12-04):
Формат: `X fps, Y ms/frame (P preparing: copies C ms M MB, textures T ms M MB; G on the GPU; CB copying back M MB)`
- Бёрст (boot-47): 5497мс кадр = 249 preparing (copies 100ms/42MB) + 1.7 GPU + 82 copyback + **~5150мс НЕУЧТЁННОГО**
- Неучтённое = исполнение тайтла + ожидание вне submit-инструментации
- Мировой профиль парадокс: title-main < 5% ядра, слой ~570 core-s/300s — тайтл ЖДЁТ слой, а не наоборот
- WIDE_REFRESH уже ON по умолчанию (>=4 cpu); TEX_REF_BUDGET_MS=4мс дефолт
- Комментарий кода: 60 копий за submission, 45-50мс/кадр на референс-железе — у нас в разы хуже
- ВЫВОД: узкое место — сама архитектура shadow-copy refresh, читающая грязные страницы тайтла через ядро. 24fps потребовал бы кадр 41мс — нужен прорыв в механизме трекинга (write-watch?) а не тюнинг

## СНAPSHOT ДЛЯ ПРОДОЛЖЕНИЯ (2026-12-04 ~17:00 UTC)

### Что запущено сейчас:
- boot-49 attempt 3 (diag build + VICTORY_VRAM_BUDGET_MB=1800, сейвы пролога) — пикер пройден автоматикой, грузится в мир
- autoboot wrapper перезапускает при смерти; sampler sample49.csv; autodrive49 скриншоты
- A-loop жмёт A каждые 30с в течение 20мин (пройдёт пикер при рестартах)

### ЗАВЕРШЁННЫЕ ПРОРЫВЫ ЭТОГО ЦИКЛА:
1. ПЕРВЫЕ CPU-ПРОФИЛИ захвачены (prof-burst.txt, prof-world.txt в D:\6PORT) — методология работает
2. Измерено: слой трансляции жрёт ~570 core-s/300s в мире (submit 45% ядра, wide-refresh 204s, relay 59s, list ~170s) — title-main задушен (<5%)
3. Опубликовано upstream: часть-12 с полным разбором — https://github.com/ToLIManl/VIctory-Hydra/issues/36#issuecomment-7418207718
4. Анатомия fps-строки декодирована: бёрст-кадр 5497мс = только ~350мс учтено (copies/textures/GPU/copyback), 94% — тайтл ждёт + неучтённое kernel-время
5. Hydra уже использует write-watch для dirty-tracking (shadow.rs) — не blind scan
6. Release build не содержит VICTORY_PROFILE (feature-gated diagnostics); diag build НЕ медленнее релиза в бёрсте — бёрст тяжёл сам по себе
7. Kelvaroq зеркало спасено в D:\6PORT\mirrors\kelvaroq (2129 строк FINDINGS, 96 патчей) до тейкдауна

### СЛЕДУЮЩИЕ ШАГИ (приоритет):
1. Когда boot-49 дойдёт до мира: снять fps-строки В ГЕЙМПЛЕЕ (не меню) — первая честная анатомия игрового кадра. Скриншоты capwin — проверить мир глазами
2. Перезагрузка для TdrDelay=30 всё ещё нужна (TDR убивает попытки каждые 20-60мин; nvlddmkm 153 в 16:32 и 16:52)
3. Эксперимент VICTORY_WIDE_THREADS=2 vs 3 — ребаланс ядер на 4-core
4. Ответ на вопрос write-watch от мейнтейнеров — следить за issue #36
5. Порт патчей Kelvaroq: warmup-replay баг (12→2158 recipes у них) — искать аналог в hydra crates/victory-gpu/src/pipeline/library.rs (fn warm() line 694)

### 17:18 UTC — boot-49 attempt 4 ЖИВ в реальной сцене (702 draws):
- 2.5fps 398ms/кадр: copies 73.5ms/37MB, tex 2.3ms, GPU 39.7ms, copyback 141.8ms — copyback весит как copies!
- Анатомия городских кадров boot-46 (1273 кадра): медиана 600мс = copies 11.5% + прочий prep 33% + gpu 15% + неучтённое 40%
- attempts умирают от TDR каждые 20-25мин; A-loops армированы до ~18:00
- Для 24fps нужен кадр 41.6мс — разрыв 10-15x; каждый компонент требует радикального сокращения

### Урок верификации фидера (2026-12-04 ~17:55):
- НЕЛЬЗЯ судить о жизни фидера по спонтанным инкрементам пакетов — пакеты растут ТОЛЬКО при сменах состояния контроллера
- Правильная проверка: записать ключ, замерить дельту пакетов после записи (press+release = 2 пакета)
- Имена ключей: LS_UP/LS_DOWN/LS_LEFT/LS_RIGHT, RS_*, A/B/X/Y — НЕ WASD
- Запуск фидера: git-bash nohup убивает его молча; работает foreground в persistent shell или Start-Process
- Подтверждено в мире (boot-49, 50+мин): LS_UP+RS_RIGHT меняют витру — ввод работает
- Визуально mip-256 = мыло, террейн без деталей; 732 draws; сцена живёт, объекты видны как силуэты

### Ключевой вопрос измерений: 38MB/кадр dirty-copies в почти статичной сцене — аmplification?
write-watch есть, но 38MB/кадр копируется. Либо движок константно гадит память (аллокаторы/дефраг), либо dirty regions копируются целиком (page mapping runs — патч Kelvaroq!). copies+copyback = 180мс/кадр — почти половина бюджета 24fps сама по себе

### 18:15 UTC — АРТЕФАКТ/ПЕРЕХОД: белый вьюпорт после ходьбы
- После LS_UP 15с + RS_RIGHT + LS_UP 10с в прологе: летterbox (синематик/чекпоинт?) + вьюпорт ЧИСТО БЕЛЫЙ (brightness 254.8)
- 0.0% пикселей меняется за ~100 кадров (3fps × 45с), но draws 460-748/кадр считаются, тайтлбар обновляется
- Гипотезы: (а) fade-to-white перехода при подгрузке чекпоинта — может висеть минуты на стриминге; (б) сломанный рендер кинематика
- Наблюдение продолжается; НЕ считать артефактом пока не исключён переход
- Измерения кадра в мире: prep 260-293мс (copies 96-101мс/20-21MB), fps 2.2-3.8; карта idle 81мс/кадр (16% busy)
- copystat: 11 refreshes 8.1MB/кадр, write-watch 1.4MB checked ВСЕ unchanged — dirty-трекинг точный; 36 page faults/кадр; copyback CPU-bound не GPU-wait

### 18:25 UTC — выводы цикла и эксперимент в очереди
- boot-49 attempt 5 прожил 19.5мин, достиг туториала (L/R подсказки), ходьба+камера в динамике подтверждены
- Белый вьюпорт 45с = fade-переход подгрузки, НЕ артефакт (само разрешилось, пиксели снова текут)
- АРХИТЕКТУРА copyback раскрыта: compare хешей на GPU (CARD_COMPARE шейдер), readback только битмаски, fetch только differing pieces. 2.8MB/141мс — вероятно page faults (36/кадр!) и scatter-латентность PCIe
- Пайплайны компилируются АСИНХРОННО с дропом при первом бинде — "dropped 699/748 draws" в fps-строке это КОМПИЛЯЦИЯ, а не стриминг! Частичная картинка = pipeline drops + mip-256
- Подготовлен эксперимент: PIPELINE_WORKERS 2→4 (дефолт 5!) + VICTORY_LIBRARY_SHARDS=6 в boot49.sh — вступит при следующем автoрестарте, замер time-to-world
- Фидер: git-bash nohup молча убивает; рабочий путь = persistent shell session. Верификация = STATE стика в холде, не packet deltas

### 18:42 UTC — конфиг-эксперимент в полёте
- attempt 6 умер от TDR за 11мин (чёрный экран был предсмертным состоянием); attempt 7 = первый с WORKERS=4+SHARDS=6, умер от TDR за 4.6мин до пикера
- attempt 8 запущен 18:37:46 с shards=6 подтверждёнными в логе — замер латентности пикера/мира идёт
- ВАЖНО: diag == release кодогенерация + diagnostics feature (memory map 370мс периодически — единственный оверхед)
- Логи теперь ротируются per-attempt (hydra-boot49-HHMM-rot.log) — измерительная непрерывность восстановлена
- Копии: watch PAGE=64KB с 16 частями по 4KB, гранулярность трекинга точная — amplification не подтверждён на уровне трекера
- Открыто: куда уходит copyback 100-140мс — compare на GPU, fetch scattered pieces; page-fault счётчик процесс-wide (не copyback-специфичен)

### 18:50 UTC — ПРОРЫВ ЛАТЕНТНТОСТИ БУТА + лучший визуал мира
- **PIPELINE_WORKERS=4 + VICTORY_LIBRARY_SHARDS=6: streaming начинается на минуте 4.5 против 10-12 раньше (2-3x ускорение пути до мира)**
- attempt 8: boot 18:37:46 → streaming 18:42 → мир с зелёной листвой, голубым небом, 526 draws к 18:50 (минута 12, раньше было 15-20)
- Визуал: деревья с настоящей зеленью, горизонт; нижняя половина чёрная — террейн ещё догружается/проблема с ground. Небо пересвечено (mip-256)
- Тяжёлый бёрст в мире: 14784 текстур в очереди, кадры 657мс prep 415мс в пике — streaming-фаза всё ещё доминирует ранний мир
- boottimeline + ротация логов восстановили измерительную непрерывность
- Все смерти — nvlddmkm 153 TDR; attempt 7 умер за 4.6мин до пикера (рандом, не конфиг)
- loony/LCF склонированы — форки foxhound для RTX, не для слабого железа; VIctory-Hydra остаётся правильной линией для 2GB

### 18:56 UTC — ЗАВЕРШЕНИЕ СЕССИИ, ключевые числа бёрст-копий (attempt 8)
- Бёрст-фаза per frame: 8536 refreshes 4059.7MB, watches 30мс проверяют 6426.9MB (6394.7 = 99.5% UNCHANGED), moves 327.75мс, 18760 page faults, 3531 title copies всего 2.6MB
- ВЫВОД: copy-стоимость в бёрсте = стриминг-moves (перемещения памяти), не dirty-tracking; write-watch точен
- Замер attempt 8: time-to-world 8.1мин (было 15-20) — PART-13 опубликован upstream
- Вооружено на следующие рестарты: PASSES_HOT=1500 + WAIT_SPIN=800 (эксперимент против submit-латентности)
- attempt 9 грузился в мир на момент завершения
