---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `sync-never-stops` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row,
  or the fixer deferred a carried finding in this round and the round before, so another round would defer it again.
  The detail below, when present, names each such finding and the fixer's reason.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F6` (MEDIUM): A beam pair still reads not_fast_forward, rewound and gone refusals, so one push refused between the check and the push ends its pusher and holds every start, and the beam's own commits then reach origin neither on its branch nor on a rescue branch Fix: Choose one of two. (a) Accept the beam carve-out, which the change description records as a design decision with no record behind it, and leave the code as it is. (b) Build the rescue for beams: in `TargetRefused`, call `fabricengine.PairRefusalStands` for every pair. Then make `parentPushState` in internal/loomcli/landingdeps.go:1260 read a beam parent's full refusal set through `fabricengine.RefusedPushStands`, so a landing still sees the refusal.
- `F7` (MEDIUM): Outside the pusher, the pre-push check of the pull request record's push and PR-Review's task push still pauses the run on a diverged or origin-ended branch, while the entry says a divergence never pauses the run Fix: Choose one of two. (a) Accept that only the pusher's check rescues and that the other checks still pause, as the change description's design decisions chose. (b) Make the non-pusher check stop its push without pausing when the verdict names sides to rescue: in `guard` (internal/loomcli/prepush.go:297-306), skip `c.pause()` when `len(verdict.rescue) > 0` and post the stop as stopped, not paused.
- `F8` (MEDIUM): Every pusher but the board's now passes a hub pause at the network gate, so a hibernate's hub pause no longer holds pushers, and a push can start after hibernate confirmed that no network operation is in flight Fix: Choose one of two. (a) Accept that a push may be cut by a suspend and is retried after wake. (b) Keep the hibernate's hub entry holding the pushers: exempt them only from the hub entries that are not the hibernate's, through a per-entry exemption like `pauserecord.SetGateExempt`, in place of `SetGateExemptAll`. Unverified for (b): how hibernate's hub entry is told apart from an operator's; I read internal/hibernateengine/watch.go:569-606 but not the writer of its entry.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): When one side of a pair diverges, the rescue covers that side alone and attemptPush returns before deps.Push, so the other side's commits reach neither origin's branch nor a rescue branch Fix: In `stopReason`'s `EntryStopped` case (internal/loomcli/prepush.go:405), when `movedPastSides(report)` names any side, set the verdict's `rescue` to both `fabriclayout.RepoCode` and `fabriclayout.RepoRecords`, as the `EntryEnded` case does at prepush.go:398, so the side origin could still take is carried to a rescue branch too while `attemptPush` (internal/runpusher/run.go:630-634) skips the pair push. Fix the `movedPastSides` doc and the `stopReason` doc line "A stopped entry names the side of each of its own branches..." to say both sides are rescued. Update the `PusherRescuesADivergedOwnBranchAndPausesNothing` row in internal/loomcli/prepush_test.go to want the call `rescue code records`. Update the summary's first bullet in _lym/landing/summary.md to say both tips go to rescue branches.
- `F2` (BLOCKING): PushRescue pushes a pair's tip to origin without the slug's teardown lock, against PATTERN-pair-remote's rule that a pair's remote steps hold it, shared for a push outside a removal Fix: Give `PushRescue` the run slug as a parameter, passed from `rescueRunTips` (internal/loomcli/prepush.go:134 and :137) as `seedSlug(location.WorktreeName)`. Before reading the tip, take the slug's teardown lock shared, as `DetachedPush` does at internal/fabricengine/teardownlock.go:106-119: call `ensureTeardownLockDir(l.HubPath, slug)` and then `lock.TryAcquireReadLock(fabriclayout.TeardownLockPath(l.HubPath, slug))`, and release the lock after the push. When the lock is not won, return an error that does not wrap `ErrRescueMoved`, so that `pushPastStop` returns it as an owed rescue. Update `TestPushRescue_KeepsARescueBranchCurrentAndOpensANewOneOverARewrite` to pass the slug.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add sync-never-stops --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule sync-never-stops --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue sync-never-stops --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept sync-never-stops` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops`.

## What to do

Settle the question only when a recorded operator decision answers the envelope's question directly.
A recorded operator decision is one of:

- A passage of the task's board entry that the entry marks as an operator decision with a date, as `Operator decision (<date>)` does.
- A board note whose body states that it records an operator decision.
- A decision-record entry added with `--by operator` that is already in the committed decision record when the escalation arrives.
- A Discussion answer that the support log's `## Interview` shows the operator gave.

These never count: an `Idea` or agent-suggestion passage, an operator view not marked as a decision, a decision-record entry added with `--by arbiter` or `--by parent`, a writer's auto-pick, and an `## Auto-mode assumptions` entry.
`--by` is an unverified label, since only `--by arbiter` is restricted, so a `--by operator` entry counts only when it was in the committed decision record before the escalation.
Never settle a question whose answer widens the task's scope, and never accept over an open design-wrong finding unless a recorded operator decision covers that finding.
At cause `budget`, decide nothing: report back to your parent session what the cause names,
which the parent settles by accepting the round or ordering another one.

When a recorded operator decision answers the question:

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add sync-never-stops --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept sync-never-stops` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue sync-never-stops` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/sync-never-stops`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
