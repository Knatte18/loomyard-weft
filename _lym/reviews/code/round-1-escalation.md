---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `dobby-parked-runs` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F5` (MEDIUM): The board entry carries two orch corrections dated 2026-11-30 that the decision record lacks, and the diff builds neither. "Hub cap": a parked run holds no slot under beam.hub_max_runs, and a resume takes a slot under both caps. HubSlots still counts a parked run, resumeParkedRuns checks no hub cap, and the change description calls this deliberate. "Paused parked runs": a pause-intent parked run reads Paused above Parked, so resumeParkedRuns never resumes it, and `lym tender resume` refuses it. Fix: Leave the code in place and defer this finding to the run's parent. Only the parent can rule whether the two board corrections bind this run, and that ruling is outside the fixer's write surface. The record takes no new entry once this review has begun, so the parent files a correction the record lacks as a board note for a new task.
- `F9` (MEDIUM): The tier2 criterion "a resume reopens the session" has no test. The change description puts it under "To check by hand" because spawnPass refuses to spawn under test, so the reopen rests only on TestPassArgs. Fix: Two choices for the parent. Build a tier2 test that runs `lym batten run <slug> --resume-parked` through the lymbin binary against a parked pair with the dobby state naming the run, then asserts the pair's reed session is live. Or record a `No test seam` entry for this criterion, naming that the dobby's pass spawn is refused under test.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The dobby's CloseParked is always refused, so a parked run's processes, session and window are never ended. registeredBattenAlive reads a running batten state plus the caller dobby's own live record as a live batten, and settledForSessionDown returns false on that before it reaches the parked check. Fix: In settledForSessionDown, read t.parked(slug) before the battenAlive branch. For a parked run, settle when no live process record of the slug carries runproc.RoleBatten (t.ownedProcesses(slug) with hasRole), skipping registeredBattenAlive's fallback that reads batten's running state plus a live parent dobby as alive, and when t.quiet(slug) reports neither goDriver nor loop, so a held Go-driver lock or step loop still refuses (see F3). A live driver strand alone still passes. Keep the order for a run that is not parked. Update the skip.go and pairteardown/doc.go docs to match. In integration_parkedreeddown_test.go, register a live runproc.RoleDobby record under the run's parent and seed a running batten record before the committed-mark down, so the test reaches this path. Release the held driver lock before that down, since F3's fix refuses a down under a held Go-driver lock. Unverified: which hubforge or runproc helper registers a dobby record in a tier2 fixture.
- `F2` (BLOCKING): A failed resume-cap notice post logs logger.Warn on every tick with no state change, which breaks PATTERN-child-processes' Log levels rule that a failure repeating each tick warns once per episode. The record-failure Warn at line 257 repeats the same way. Fix: Add a logger.EpisodeSet field to daemon (beside parkCloses), for example parkCapNotices. In noticeParkResumeCap, call its Fail(run.Slug, ...) on a failed post and on a failed updatePark, and Recover(run.Slug, ...) once the post and the record succeed. Replace both logger.Warn calls.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue dobby-parked-runs --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept dobby-parked-runs` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add dobby-parked-runs --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept dobby-parked-runs` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue dobby-parked-runs` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/dobby-parked-runs`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
