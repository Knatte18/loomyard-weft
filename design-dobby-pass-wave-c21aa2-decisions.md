# Run the pusher inside the dobby instead of one process per round window

`dobby-pass-wave-c21aa2-decisions` · Task · feature · running · Code-Burler-Review

Report: `docs/research/dobby-pass-wave-followup-004f87.md`, the deployed dobby measured on Neve on 2026-12-19 while it drove 13 to 15 runs.

## Seen

After the in-process passes, the dobby's direct children fell from about 3,600 starts per hour to about 270.
About 161 per hour of those are `lym loom pusher` processes, one per round window per run.

## Wanted

- The dobby runs each run's pusher work in its own process, as it now runs the passes, so no `lym loom pusher` process starts per round window.
- Measure the dobby's direct child starts per hour before and after on a hub driving several runs, and state both in the change description.

The dobby's own CPU, about 0.4 of a core, is left as it is: no profiling work in this task.
