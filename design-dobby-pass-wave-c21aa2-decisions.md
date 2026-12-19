# Decide on the dobby CPU and pusher starts after in-process passes

`dobby-pass-wave-c21aa2-decisions` · Note · feature

Depends on: [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md)

Report: `docs/research/dobby-pass-wave-followup-004f87.md`, the deployed dobby measured on Neve on 2026-12-19 while it drove 13 to 15 runs.

Findings that ask for a decision:

1. CPU halved, to about 62 CPU minutes per hour for the dobby and its descendants against about 120 before, yet the dobby's own threads, which now run every batten pass, kept about 0.4 of a core busy. Decide whether to profile the dobby's own CPU for a further cut.
2. No pass process starts any more, and the dobby's direct children fell from about 3,600 starts per hour to about 270; 161 per hour of those are `lym loom pusher` processes, one per round window per run. Decide whether the pusher's starts are worth folding into the dobby too.