---
round: 2
cause: decision
unreadable: false
live_red: false
awaits_operator: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `land-pusher-skips-main` has stopped at round 2 and is `awaiting` a decision.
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

- `F1` (BLOCKING): The subtest AFailedDoneWriteHoldsBackNoPushOfALaterLanding still replaces deps.Parent.DoneWrite with a function that returns a hand-written error (`the board is busy`) for run one. That stands in for the board module's output, which PATTERN-test-stand-ins forbids. Fix: Choose one. (a) Provoke the done-write failure in the real board module through state it reads, as PATTERN-test-stand-ins allows: remove a file or make it unreadable, or write state through the module's own writer. Keep the subtest's assertions that origin reaches two's tip, that one's landing still stands and that IntervalS is 120. Unverified: no state was found that fails run one's SetStatusPushed alone. A whole-board failure such as permkit.Chmod(t, filepath.Join(f.h.BoardDir(), "board.json"), 0) also fails two's done write, so the assertion on two would become `two not done, both landings standing`. It is also unverified that prepareParent's PullBolt refresh and pushParent's owner reads pass over an unreadable board.json. (b) Keep the stand-in, with the run's parent recording the departure from PATTERN-test-stand-ins as an accepted exception, since no real-state route was found. Fact appended this round: the round-1 fixer's failDoneWriteOf helper is no real-state route either; see F7.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The subtest AFailedDoneWriteHoldsBackNoPushOfALaterLanding still replaces deps.Parent.DoneWrite with a function that returns a hand-written error (`the board is busy`) for run one. That stands in for the board module's output, which PATTERN-test-stand-ins forbids. Fix: Choose one. (a) Provoke the done-write failure in the real board module through state it reads, as PATTERN-test-stand-ins allows: remove a file or make it unreadable, or write state through the module's own writer. Keep the subtest's assertions that origin reaches two's tip, that one's landing still stands and that IntervalS is 120. Unverified: no state was found that fails run one's SetStatusPushed alone. A whole-board failure such as permkit.Chmod(t, filepath.Join(f.h.BoardDir(), "board.json"), 0) also fails two's done write, so the assertion on two would become `two not done, both landings standing`. It is also unverified that prepareParent's PullBolt refresh and pushParent's owner reads pass over an unreadable board.json. (b) Keep the stand-in, with the run's parent recording the departure from PATTERN-test-stand-ins as an accepted exception, since no real-state route was found. Fact appended this round: the round-1 fixer's failDoneWriteOf helper is no real-state route either; see F7.
- `F7` (BLOCKING): failDoneWriteOf rewrites the bytes of the board module's board.json by hand, giving the entry `depends_on: [ghost]`. Store.validateWrite refuses to write that state itself (internal/boardengine/store.go:503-506, `dangling dependency`). PATTERN-test-stand-ins says a record of another module is written by that module's own writer and the test edits no byte of it, so this helper is a forbidden stand-in. It drives two new subtests: ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin and ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError. Fix: Delete failDoneWriteOf, together with the encoding/json import if nothing else uses it. In both subtests, provoke the board's failure through state it reads that the pattern allows, by making the board file unreadable with permkit.Chmod (internal/testkit/permkit, which restores the bits in a cleanup). In ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError, call permkit.Chmod(t, filepath.Join(f.h.BoardDir(), "board.json"), 0) before f.deps(target).Parent.DoneWrite("one"). Assert err != nil and !errors.Is(err, boardengine.ErrTaskNotFound). Then restore the mode with os.Chmod(path, 0o644) before f.done("one"), since f.done reads board.json through ReadTasks and fails the test on a read error. In ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin, make the same chmod after the push, and restore the mode before the assertions that call f.done. Unverified: that OpenHub, the PullBolt refresh in prepareParent and the RunOwner reads in settleOnOrigin and pushParent get past an unreadable board.json, so that the pass reaches DoneWrite and pushParent rather than ending earlier. ReadOwners' source file was not read. If the pass ends before pushParent, the second subtest no longer reaches the skip at internal/runpusher/parent.go:563-566, and the gap goes to the parent with F1.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add land-pusher-skips-main --by parent`.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- none while `beam.autonomy` is full or cannot be read: only the operator settles this round, so report back to your parent session
- `lym loom circling accept land-pusher-skips-main`, once that level reads lower than full

After a circling verb, resume the run with `lym loom resume`. This round is at or past the perch's hard cap and holds what no accept passes while beam.autonomy is full or cannot be read, so only the operator settles it: set beam.autonomy for the task to a readable level other than full for this one accept and run `lym loom circling accept land-pusher-skips-main`, or raise the perch's hard cap and run `lym loom circling continue land-pusher-skips-main`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add land-pusher-skips-main --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. While the task's `beam.autonomy` is `full`, or cannot be read, run no circling verb and skip the resume step below.
This round is at or past the perch's hard cap and holds what no accept passes at that level:
report back to your parent session, which relays the operator's two ways forward named above, and the run stays `awaiting`.
Once the level reads lower than `full`, `lym loom circling accept land-pusher-skips-main` ends the segment unconverged on this round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/land-pusher-skips-main`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
