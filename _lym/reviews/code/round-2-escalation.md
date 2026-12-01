---
round: 2
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `risk-tier-by-paths` has stopped at round 2 and is `awaiting` a decision.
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

- `F20` (MEDIUM): The rank takes only loom.code.max_bounces and loom.code.hard_max_bounces from the named profile and drops the block's reviewer models, fans and other modules' keys, while the board entry says the changed paths pick the run's review profile. The parent holds this finding and the record has no added entry settling it. Fix: Two choices for the run's parent. Accept the gap: the budget alone sets review depth, as the change description's Design decisions say. Or build it: widen ApplyCodeBudget, renamed to match, to lay every loom.code key of the profile's block over cfg, with TestApplyCodeBudget rows for reviewer_model and reviewer_fan, and update the gate.risk comment in internal/gateslot/template.yaml and the Risk budget section of internal/loomcli/doc.go.

### BLOCKING findings of the round's review

- `F16` (BLOCKING): wireLanding adds a second literal "Code-Review" segment name in package loomcli, beside the loomSegmentPerches key at internal/loomcli/wiring.go:1548, against PATTERN-code-conventions: a name that can go stale is one named constant, never a repeated literal. Fix: In internal/loomcli/wiring.go, beside `const planReviewSegment = "Plan-Review"` (line 1499), declare `// codeReviewSegment is the review segment of the Code-Review perch.` and `const codeReviewSegment = "Code-Review"` (package loomcli has no identifier of that name; the loomrecipe one is unexported and in another package). Replace the map key `"Code-Review": loomengine.PerchCode` in loomSegmentPerches (wiring.go:1548) with `codeReviewSegment: loomengine.PerchCode`, and replace `c.env.Segments["Code-Review"]` in wireLanding (internal/loomcli/sharedbootstrap.go:501) with `c.env.Segments[codeReviewSegment]`. In internal/loomcli/riskbudget_integration_test.go, TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget, `c.env.Segments["Code-Review"]` may stay a literal, since the test pins the name.
- `F17` (BLOCKING): Two new messages in riskbudget.go spell config keys as Go literals, against PATTERN-config-key-names (a key named in a message is rendered in Go by configengine's key-name helper from named constants): the Warn at :56 writes "gate.risk", and the hard-cap way forward at :97 writes "loom.code.hard_max_bounces". Fix: In internal/gateslot/keynames.go, inside the risk const block, add `// RiskKey is the gate.yaml mapping that holds the path risk ranking.` and `RiskKey = "risk"`, and add `// RiskKeyName returns the full name of the gate.yaml mapping that holds the path risk ranking.` with `func RiskKeyName() string { return keyName(RiskKey) }`. In internal/loomcli/riskbudget.go:56 build the Warn text as `"loom: could not read the task's change to rank it under "+gateslot.RiskKeyName()+"; the run keeps its own Code-Review budget"`. At riskbudget.go:97 replace the literal `loom.code.hard_max_bounces` in the format string with a `%s` fed by `loomengine.FullKeyName(reviewbudget.HardKey(string(loomengine.PerchCode)))` (both exported; loomcli already imports reviewbudget in circling.go, so add the import to riskbudget.go), keeping the rendered text `lym config profiles --set <name>.<recipe>.loom.code.hard_max_bounces=<n>` that TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget asserts.
- `F18` (BLOCKING): Two new loom refusals in withRiskBudget have no test that reaches them and asserts their message, against PATTERN-refusal-way-forward: the invalid-budget refusal built by invalid() at internal/loomcli/riskbudget.go:85 and :91 ("config key profiles.<name>.<recipe>.loom.code...; way forward: fix it with lym config profiles"), and the former-recipe-name refusal wrapped at :73 ("config key gate.risk.<level>_profile: run profile ... the recipe's former name; way forward: rename the block"). Fix: In internal/loomcli/riskbudget_integration_test.go, TestWithRiskBudget_FollowsTheTaskChange, after the `odd` hard-cap check and before the origin rewrite (the pair then holds the core/c.go commit, so the change ranks high), add two checks. First: `writeConfigFile(t, configengine.ConfigFile(hub.BoardDir(), "profiles"), "bad:\n darn:\n loom: {code: {max_bounces: -1}}\n")`, a gate copy of riskTestGate with Risk.HighProfile "bad", and assert withRiskBudget(location, shedrun.RecipeDarn, ...) returns an error holding "profiles.bad.darn.loom.code.max_bounces" and "lym config profiles". Second: write profiles.yaml as `"old:\n loom:\n loom: {code: {max_bounces: 1}}\n"` ("loom" is the tapestry recipe's former name in runprofile's recipeRenames), set Risk.HighProfile "old", call withRiskBudget(location, shedrun.RecipeTapestry, ...) and assert an error holding "gate.risk.high_profile" and "rename the block". Each later writeConfigFile replaces the file whole; unverified that writeConfigFile overwrites rather than appends, read internal/loomcli/autonomy_integration_test.go:23 first.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add risk-tier-by-paths --by parent`.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling accept risk-tier-by-paths` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add risk-tier-by-paths --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept risk-tier-by-paths` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/risk-tier-by-paths`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
