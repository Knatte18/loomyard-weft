# Full autonomy: a periodic dobby check finds stuck runs, takes in issues and triages bugs

`full-autonomy-dobby-check` · Task · sketch, dobby, board, orch, creel, arbiter, shed · starting · Worktree-Create

Decision record: [Sketch](decision-full-autonomy-dobby-check.md)

## Seen

Under `beam.autonomy: full`, work still waits for the operator.

- Runs stall without the orch or parent being told.
  On 2026-11-30 two Code-Bouncer escalations waited on arbiters that never started, and the operator found them stuck before the orch did.
  Each arbiter attempt directory held only `attempt.json`, with an empty `strand_guid` and no `prompt.md`, envelope or verdict:
  `hub-wide-max-runs` attempt-2 and `landing-batch-gather-window` attempt-1.
  An arbiter spawned minutes later for `burler-fixer-stencil-fixes` did run.
  The cause of the failed spawn is not traced (GitHub issue #319).
- A darn writer at `ahead-await-merge` sat idle 30 minutes, which dobby reported only as an idle notice.
- Runs file findings as GitHub issues on the hub repository, and runs and agents file notes on the board, such as bugs.
  Nobody takes either in unless the operator acts; the orch runs intake only when the operator asks (operator, 2026-11-28).

## Operator decisions

- 2026-11-28: autonomy comes in levels of scope.
  The first level acts only on tasks already released: it settles their stops and lands them.
  The next level also picks up notes and incoming issues, decides what to do with each, and may turn them into tasks and start them.
  Turning a note or issue into a task is the risky step, since autonomy could start large work the operator would not approve;
  raddle splits are the example, as their first draft is regularly reshaped by the operator.
- 2026-11-30: `beam.autonomy: full` is to mean full autonomy.
  Nothing may stall silently; incoming bugs are triaged and fixed automatically, and board intake runs automatically.
- 2026-11-30: the mechanism is a periodic dobby check in lym code, not an orch procedure.
  When something needs an orch, dobby sends a creel message to the orch or orchs it concerns; the orch's part is acting on that message.
- 2026-11-30: dobby, not the orch, runs intake.
  Dobby checks for open issues itself at no model cost and, when there are any, spawns its own intake agent, so the orch never runs intake.

## Idea

One periodic dobby check under `full`, with three parts.

### Stuck runs

Already on main from `eba83180a` ("Dobby posts severe halts to Slack and chases unsettled stalls"): a chase of `settle: orch` halts, dead drivers past the respawn cap and unanswered creel questions.
Build on it, and add only the stalls below that it does not cover.

Sweep every run in flight and mail the run's parent orch for each stall with no settling action under way:

- a halt or `awaiting` state with no arbiter, fork or agent working on it within a short bound;
- an arbiter attempt whose strand has not started within a few minutes of `spawned_at`, or whose deadline passed;
  the mail says the arbiter is missing and the halt is the parent's to settle, instead of leaving it to the attempt's deadline;
- a run whose agents are idle and whose state records no wait;
- a gate or verify past its budget;
- a run whose status has not changed for longer than its row's usual time.

Each mail names the run, what is stuck, since when, and the action the orch can take.

### Arbiter spawn failure

Trace and fix why the arbiter did not spawn (issue #319).

### Intake and triage

- Check the hub repository for open issues, as `lym board intake list` does.
- When the list is non-empty, spawn an intake agent bound to the intake rules the orch role gives its intake fork today
  (note, fold, close as noise or as already fixed).
- When that agent ends, mail the orch one line naming the notes it filed and the issues it closed.
- Find new bug notes on the board and mail the orch to triage them:
  bundle them by package, chain them against running and waiting tasks, and start them as darn light.
- Report what was started.

## Open

- What the check never starts on its own; likely raddle splits, projects, features, and darn solid or wide.
- How the scope levels combine with `beam.autonomy`'s levels `true` and `full`; the 2026-11-30 decisions tie the second level to `full`.
  Under both, the orch role (`contracts/orchrole/role-autonomy.md`) has the orch file no task beyond a merge task;
  the role must change so that under `full` the orch files and starts bug tasks on dobby's message.
- The check's period and bounds, and how it shares a home with the stop settling project `self-healing-autonomy` builds.
