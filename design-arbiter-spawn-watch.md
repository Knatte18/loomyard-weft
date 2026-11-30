# Run watch flags an arbiter that never started

`arbiter-spawn-watch` · Note · bug, arbiter, dobby, shed

## Seen

On 2026-11-30, after the `bc7ba275d` autonomy rename deployed, two Code-Bouncer decision escalations got an arbiter attempt directory holding only `attempt.json`, with an empty `strand_guid` and no `prompt.md`, envelope or verdict:
`hub-wide-max-runs` attempt-2 (spawned 09:59 local, deadline 10:29) and `landing-batch-gather-window` attempt-1 (10:19).
An arbiter spawned at 10:23 for `burler-fixer-stencil-fixes` did run.
The runs sat halted with no notice that the arbiter had not started; the operator saw them stuck, and the orch settled both by hand.
The cause of the failed spawn is not traced (GitHub issue #319).

## Idea

- Trace and fix why the arbiter did not spawn.
- Under autonomy, the run watch checks each open arbiter attempt: when no arbiter strand has started within a short bound (a few minutes) of `spawned_at`, it tells the parent at once that the arbiter is missing and the halt is the parent's to settle, instead of leaving it to the attempt's deadline.
