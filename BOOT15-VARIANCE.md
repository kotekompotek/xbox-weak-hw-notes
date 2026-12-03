# boot-15: device-hang variance measurement — survival doubled

boot-13 config repeated exactly. Result: third consecutive loading-wall
survival (reproducibility confirmed), and in-world survival roughly DOUBLED:
~15-17 minutes (01:10 world-entry thrash → 01:27:18 device hang) vs
boot-13's ~7-9 minutes. Same death signature: device stops responding while
the submitting thread prepares a submission; no allocation failure precedes.

Zero compile refusals again — the warm 76.8 MB library held. Library size
did not grow further (76.8→76.8 MB): at world scale 0.2 the pipeline
population has converged — every needed pipeline already exists.

Interpretation: the device hang is probabilistic, not deterministic, and
correlates with memory-pressure event rate. As compile activity vanished,
survival time doubled. The remaining pressure source is streaming paging
itself — the machine's physical ceiling — but survival length is tunable,
not fixed. Combined with the boot-14 ablation (content reduction necessary),
the picture is complete: the formula survives loading deterministically,
and in-world lifetime scales inversely with memory-pressure event rate.
