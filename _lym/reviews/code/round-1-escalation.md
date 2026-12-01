---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-provisioning` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The tier1 contract test runs only the real apt-get update. The record's Constraints and Acceptance criteria also ask it to run the real apt-get -s install of a package the sources lack and compare that against its recording. No such recording exists, and the change description drops that half on the writer's own call. Fix: Leave the code in place and defer this finding to the run's parent. Its only sound change is a ruling, which lies outside the fixer's write surface. The parent either supplies a root recording of `apt-get -s install <package the sources lack>` on Septim, from which the fixer adds the comparison to this test, or rules this half out of scope. A correction the record lacks goes in as a board note for a new task. Never hand-write the answer.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A GOROOT send that fails part-way still ends with FrameGoEnd. writeGoRoot returns before archive.Close, so the stream stops at a tar entry boundary. The farm's tar reader takes that as a clean end, so a partial distribution is kept as the caller's Go version. Fix: In `(*hub).provision` in internal/farmlisten/provision.go, when `writeGoRoot` returns an error, log it and call `held.conn.Close()` instead of sending `FrameGoEnd`, then return. The farm's connection context then ends, the `context.AfterFunc` in `beginProvision` closes the spool, `unpackFiles` fails with errSpoolClosed, and `storeGo` removes the staging directory without keeping anything. Send `FrameGoEnd` only after `writeGoRoot` returned nil. Add a test row to `TestWriteGoRoot`, or a farm-side tier1 row, with a dangling link placed after `bin/go` (for example `misc/dangling -> ../nowhere`), and assert that no `<Go dir>/<version>` directory is kept. Unverified: that the new row fails before the fix; it rests on archive/tar's Reader.Next returning io.EOF at a block boundary that has no end-of-archive blocks.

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

- `lym loom circling continue farm-provisioning --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-provisioning` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add farm-provisioning --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-provisioning` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-provisioning` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-provisioning`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
