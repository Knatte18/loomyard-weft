---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `finalize-gate-reruns-same-head` has stopped at round 1 and is `awaiting` a decision.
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
Settle each remaining finding yourself, a design question included, and follow a recorded operator decision that answers it.

- `F3` (MEDIUM): A probe pass takes the chain tip tree's pass of every other test as the prefix tree's pass, so a prefix that breaks a test a later run in the chain mends now lands with no gate over its own tree; the board entry's Idea only skips a whole gate on a head where one already passed. Fix: Leave the code as it stands and defer this finding to the run's parent, which rules on one of two choices: accept the gap the change description names under Design decisions (a prefix's tree is never gated whole after a passing probe), or keep the whole gate on a prefix whose probe passed when the prefix is shorter than the chain, which gives up part of the saving.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A passing probe stands for a prefix's whole gate, but the probe can hold only the lowest failing tier's tests, so a prefix that breaks a higher-tier test the chain's gate also failed lands unchecked. Fix: In `gateChainCommit`, take a passing or skipped probe as the prefix's pass only when the probe's tests hold every test the chain gate's first failure report named; otherwise keep running the whole gate after a passing probe, as before the diff. Today `bisectBatch` gets the rerun's result (`verifygate.go:395-408` returns `second`), and the rerun call from `gateslot.FailedTestsCall` stops at its first tier whose tests fail again (`internal/gateslot/tiers.go:656-658`, `:708`), so the probe built from it by `failedTestsProbe` misses the later tiers' failures. Carry the first report's tests to the bisection, for example by having `leadBatch`'s gate capture `first` in `rerunTestFailure` through a hook on `verifyGate` beside `onFlakyPass` (no such hook exists yet; unverified that it is the smallest seam), and compare against `probe.tests`. Make the comments true to the result: `doc.go:110-111`, `finalize_batch.go:508-509` and `:602-603`, and `verifygate.go:438-439`. Add a row to `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns` (or to the bisection flow test) where the chain failed in two tiers, the probe holds only the first tier's tests and passes, and the whole gate runs.
- `F2` (BLOCKING): The PATTERN-landing background still says each bisection prefix runs its whole gate when the failed tests pass, which the diff no longer does, and no Pattern-Departure trailer explains it. Fix: Rewrite the Bisection bullet's second line in `pattern/PATTERN-landing.md` to the rule the code holds once F1 is fixed: each prefix first runs the chain's failed tests alone; a prefix where they fail again fails, and one where they pass passes without its whole gate when they cover every failure of the chain's gate, else it runs its whole gate.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add finalize-gate-reruns-same-head --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule finalize-gate-reruns-same-head --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue finalize-gate-reruns-same-head --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept finalize-gate-reruns-same-head` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add finalize-gate-reruns-same-head --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept finalize-gate-reruns-same-head` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue finalize-gate-reruns-same-head` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-reruns-same-head`.

Otherwise record nothing and report back to your parent session, which settles the round.
The run stays `awaiting`.
