# Arbiter never spawned for two review escalations after a deploy

`arbiter-not-spawned-after-deploy` · Note · bug, arbiter

Imported from [issue #319](https://github.com/Knatte18/loomyard/issues/319).

On Neve, two Code-Bouncer decision escalations got an arbiter attempt directory holding only `attempt.json`, with `"strand_guid": ""`, and no `prompt.md`, envelope or verdict:

- hub-wide-max-runs, attempt-2, spawned_at 2026-11-30T09:59:41+01:00, deadline 10:29:41; still empty at 10:23.
- landing-batch-gather-window, attempt-1, spawned_at 10:19:31+01:00; empty.

Arbiters spawned before 09:57 local (when the `bc7ba275d` autonomy rename landed and deployed) worked, and one spawned at 10:23 for burler-fixer-stencil-fixes did run.
Around the same time LOOM's notices were stamped `autonomy: false` while DOBBY's read `full` for the same runs, which suggests a long-lived process on the pre-rename binary refusing `full`.
Not traced.

The runs sat halted at Code-Bouncer with nothing showing the arbiter had not started; the operator noticed them stuck, and the orch settled both by hand.
Expected: an arbiter that fails to spawn is reported to the parent at once, not left to its deadline.
