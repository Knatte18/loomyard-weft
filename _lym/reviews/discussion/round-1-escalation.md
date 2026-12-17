---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `loomcli-test-restructure` has stopped at round 1 and is `awaiting` a decision.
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

- `F10` (MEDIUM): Aim 2 of the board entry asks for reads of refs, HEAD, branches, worktrees and config to move in process. D8 moves none, because loomcli's own reads are go-git already or IsAncestor, which the boundary rule keeps in git. The reads that still run git sit in fabricengine and landingshed beneath the verbs, which Scope puts out. Only the parent can say whether that answers the aim or whether those engines' reads belong to this task Fix: For the run's parent: choose to accept D8 as the answer to aim 2, with the engines' reads left out of this task's scope, or to name the reads beneath the verbs that this task must move in process (for example fabricengine's worktree and config listings). The record keeps its aim-2 Open risks line until that answer comes as an added entry.
- `F11` (MEDIUM): run-machinery-core (Ready, queue 11) changes internal/loomcli/wiring.go, wiring the Bouncer predicates at wiring.go:941 per its body. autonomy-two-levels depends on it. Tasks D and F move rules out of wiring.go and the other files those tasks change, and lower the files' ratchet entries, so whichever lands second meets a moved rule and an entry that refuses growth. Only the parent can order work across runs Fix: For the run's parent: choose whether D and F (and E, which shares `cmd/lym/filelength_test.go` per F2) depend on `run-machinery-core` and `autonomy-two-levels`, or run first and leave those two tasks to rebase onto the moved rules. The answer sets D1's `depends_on` column.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D3 moves the refusals of finalizeguard.go and settledguard.go into internal/loomcore, which imports only the standard library and does no I/O; the guards rest on shedengine, shedadapters.SettleLive (disk reads), loomrecipe, loomshed and landingshed.DirtyParentRefusal, are already functions over injected seams with tier0 tests, and no queue-family test reaches them, so the move breaks PATTERN-leaf-packages and cuts no git call Fix: In D3, delete the sentence "The refusals of `internal/loomcli/finalizeguard.go` and `internal/loomcli/settledguard.go` move into `internal/loomcore` as functions over the facts the guards read, with tier0 rows." and take `finalizeguard.go`, `settledguard.go`, their tests and "the callers of the two guards" out of D3's Files line. In the D3 acceptance criterion, delete "; `internal/loomcore` holds tier0 rows for each refusal of `finalizeguard.go` and `settledguard.go`". State in D3's rationale that the guards stay: `finalizeDirtGuard` and `settledSegmentGuard` already take their reads as injected functions and are tested at tier0 (`internal/loomcli/finalizeguard_test.go:20`, `internal/loomcli/settledguard_test.go:20`); the dirt refusal's text is `landingshed.DirtyParentRefusal`, which `internal/landingshed`'s own Finalize renders too; `settledSegmentGuard` reads `shedadapters.SettleLive` lazily, only for a target in a review segment; and no `finalize_queue_*` test calls either guard. Add the guard move to support-log.md's Rejected alternatives with that reason.
- `F2` (BLOCKING): D1 says B to F share no file, but D5 (task D) and D6 (task E) both shrink ratcheted files, and cmd/lym/filelength_test.go requires each entry to equal its file's line count, so D and E both edit adjacent lines 41-43 of that one map in parallel; the guard callers D3 hands B also include F's aheadawait_integration_test.go:285, and settledGuard composes D's aheadCheckGotoGuard Fix: In D1's table, make E's `depends_on` read `A, D` (or D's read `A, E`), and add to D1 the sentence: "`cmd/lym/filelength_test.go` holds the ratchet entries of `wiring.go`, `landingdeps.go` and `decision.go` on adjacent lines, and each entry must equal its file's length, so D and E, which both lower entries there, run one after the other." Correct D1's Rationale to say that B, C and F run in parallel once A lands, with D and E in sequence. F1's removal of the guard move from D3 clears the `aheadawait_integration_test.go` and `aheadwiring.go` overlaps. If F1 is not applied, give the goto guards, their callers (`drivewiring.go`, `arm.go`, `arbiter.go`, `arbiterconsume.go`, `cli.go`), `aheadwiring.go`'s `aheadCheckGotoGuard` and the `settledGuard` call in `aheadawait_integration_test.go` to one task.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add loomcli-test-restructure`.
The verbs that record the segment's outcome:

- `lym loom circling continue loomcli-test-restructure` for a round over the amended record
- `lym loom circling accept loomcli-test-restructure` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add loomcli-test-restructure --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept loomcli-test-restructure` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue loomcli-test-restructure` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/loomcli-test-restructure`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
