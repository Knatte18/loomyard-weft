# Dobby sweeps for stuck runs and mails the orch

`dobby-stuck-run-sweep` · Note · bug, dobby, creel

## Seen

Under `beam.autonomy: full`, runs still stall without the orch or parent being told.
On 2026-11-30 two Code-Bouncer escalations waited on arbiters that never started (`arbiter-spawn-watch`), and the operator found them stuck before the orch did.
A darn writer at `ahead-await-merge` sat idle 30 minutes, which dobby did report, but only as an idle notice.

## Operator decision (2026-11-30)

Dobby must tell the orch about anything stuck; nothing may stall silently.
This is a periodic dobby check, and when something needs an orch, dobby sends a creel message to the orch or orchs it concerns.

## Idea

A periodic dobby sweep over every run in flight that mails the run's parent orch for each stall with no settling action under way:

- a halt or `awaiting` state with no arbiter, fork or agent working on it within a short bound;
- an arbiter attempt whose strand never started, or whose deadline passed (`arbiter-spawn-watch`);
- a run whose agents are idle and whose state records no wait;
- a gate or verify past its budget;
- a run whose status has not changed for longer than its row's usual time.

Each mail names the run, what is stuck, since when, and the action the orch can take.
It shares its home with the intake and triage check of `autonomy-intake-runs`.
