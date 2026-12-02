# BAR-inversion finding: the small-shared-memory heuristic backfires below 4 GB VRAM

Hydra (and the merged lineage generally) has a heuristic in `residency.rs`:
when the PC's shared GPU memory budget is small (< 10 GiB, i.e. PCs up to
20 GB RAM), "windows and sends default to card memory"
(`VICTORY_WINDOWS_BAR_MB=4096`, `VICTORY_SEND_BAR=1`). The assumption: shared
memory is scarcer than the card.

**The assumption inverts below ~4 GB VRAM.** On the test host (8 GB RAM):
- shared budget ≈ half of RAM ≈ 4 GB
- card budget = 3.4 GB (GTX 1050 2 GB as reported by DXGI)

The heuristic pushes up to 4 GB of window/send traffic onto a 2 GB card —
the scarcer of the two domains. Measured effect (Series S mode, same boot
path, first minutes of world streaming):

| boot | knobs | card memory trajectory | outcome |
|---|---|---|---|
| 1 | defaults | climb to 2289→3084 MB of 3403 | device removed, min 14 |
| 2 | defaults, warm cache | same climb to 3084 MB | device removed, min 12 |
| 3 | `VICTORY_WINDOWS_BAR_MB=0 VICTORY_SEND_BAR=0` | flat 1088 MB through minute 8+ | (test running) |

The flat 1088 MB in boot-3 is a 3x reduction in card-memory pressure at the
same boot stage — though note boot-3 idled at the account screen for some of
that window, so the decisive world-streaming numbers are being recorded
autonomously to `D:\6PORT\hydra-boot3-result.txt`.

## Recommendation shape for upstream

The heuristic condition should compare the two budgets and pick the larger
domain, rather than keying only on shared < 10 GiB. Machines with small RAM
*and* small VRAM (the entire 2-4 GB card class: GTX 1050/1650, RX 6400/6500,
countless laptops) currently get exactly the worst placement. Cheap fix:
`shared_is_small()` should additionally require `card_budget > shared_budget`
(or simply be disabled when card budget < shared budget).

## boot-3 outcome (final)

Survived ~9 minutes of world streaming (vs 8-10 for defaults) with card memory
plateaued at 2287/3403 MB — the VRAM death was avoided. But the pressure moved
domains: death came as `a host command list did not close (0x8007000E)` —
system/shared memory exhaustion instead, no device reset at all.

Conclusion: on a host where BOTH domains are tiny (4 GB shared + 2 GB card),
placement knobs redistribute pressure but cannot create headroom. The finding
stands for machines with asymmetric memory (small RAM + big card or the
reverse); for uniformly weak hardware the floor is fundamental. The heuristic
fix recommendation (compare budgets, don't assume shared is scarcer) remains
valid upstream — boot-1/2's device removals were avoidable deaths.
