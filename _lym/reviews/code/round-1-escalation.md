---
round: 1
cause: decision
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `jacquard-start-refusal` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The Record-Seed Stuck recoveries are not exercised end to end. The board entry's Delivers clause and acceptance criteria D4 ask that a tapestry run and a re-seeded jacquard run each run Discussion on resume. Both subtests stop at Discussion-Write before lym loom resume, and no test reaches the Stuck reason's batten-pair case. Fix: Two choices for the parent. (a) Build the missing coverage. Add a tier-2 test with a real tmux server and the providerless shuttle config the loomcli smoke fixtures use. For a tapestry run, and for a jacquard run re-seeded as tapestry, it follows `lym loom goto --to Discussion-Write`, `lym loom start` where the case needs it, and `lym loom resume`, then asserts that the status file shows Discussion-Write running. Unverified: that the providerless config lets Discussion-Write start without an LLM; read the loomcli tier-2 smoke tests first. (b) Accept the gap. Tier 1 cannot drive Discussion, because resume needs a tmux server. The current tests pin the run reaching Discussion-Write and the start committing the tapestry seed. The parent rules on which choice applies; the fixer leaves the code as it is until then.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The new recordWriteEngine constant declares the RecordWrite engine name a second time in loomcli instead of once in the registry package, against PATTERN-code-conventions' named-constants rule and its debt clause Fix: In internal/shedrecipe/registry.go, beside LoomSeedEngine, add an exported `LoomRecordWriteEngine = "RecordWrite"` constant with a one-line doc comment saying it is the engine of a loom recipe's Record-Write row. Use it for the registry map key (registry.go:28), for the second element of LoomRecordEngines (registry.go:65) and for `const entry` in internal/shedrecipe/entries_recordwrite.go:16. In internal/loomcli/decision.go, delete the local `recordWriteEngine` constant and its comment (lines 631-632), and compare against `shedrecipe.LoomRecordWriteEngine` in entryRecordRow. decision.go already imports shedrecipe.
- `F2` (BLOCKING): refuseMissingStoredRecord returns three new failures of lym loom start and lym loom step with no way forward clause, against PATTERN-refusal-way-forward. These are the raw status-file stat error, the board open failure and the stored-record read failure. A board parse failure is not a raw I/O failure the refusal spec exempts from a reaching test. Fix: In refuseMissingStoredRecord (internal/loomcli/sharedbootstrap.go:276-296), wrap each of the three errors with a trailing way forward that names the fix and the re-run. Wrap the os.Stat error (when it is not fs.ErrNotExist) and the two board errors at lines 286 and 290 in the same form, for example `fmt.Errorf("loom: read the entry's stored decision record: %w; way forward: fix the cause it names, then run the verb again", err)`. The helper is shared by start and step, so the text names neither verb. Then add a reaching test for the board-read failure that asserts the message with its way forward. A tier-0 test cannot do it, because the helper needs a loomCLI over a real location. Add it as a subtest of TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly in internal/loomcli/jacquardrecord_integration_test.go: a jacquard seed, a board.json in fabriclayout.BoardDir(loc.HubPath) that does not parse, and `lym loom start`. Unverified: that the verb's hub reconcile, which runs before the bootstrap, does not rewrite or refuse on a board.json that does not parse. If it does, make the record file unreadable instead, with permkit.Chmod per PATTERN-test-isolation, on an entry flagged discussed.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which only the parent accepts. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue jacquard-start-refusal --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept jacquard-start-refusal` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add jacquard-start-refusal --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept jacquard-start-refusal` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue jacquard-start-refusal` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/jacquard-start-refusal`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
