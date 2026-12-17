---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `gate-package-ratchet` has stopped at round 1 and is `awaiting` a decision.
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

- `F11` (MEDIUM): The entry asks to count processes started and time in waits on a deadline or poll, but a non-git process that a test or the code under test starts itself and every timer wait in a select or channel receive go uncounted, and only the change description records the gap. Fix: Leave the code in place and defer this to the run's parent, since the fixer cannot widen or narrow the entry. The choices are two. Accept the gap, so the counts cover git, the kits' own processes, tmux servers and time.Sleep, with CPU time as the only measure of the rest. Or build what is missing: a counted start in internal/testkit for the test files that call exec.Command directly, about 210 lines by a search that leaves out git and tmux, and a counted wait helper for the polls. A process that production code starts stays out of reach of a test kit under either choice.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Baselines are written by finalize alone under the tier number it ran, which in this hub is tier 2 or 4, so the tier 0 and tier 1 runs of every card, batch, webster, darn-write and code-burler-fix call find no baseline and never judge cost. Fix: In internal/gatecli/ratchet.go, when a package has no baseline in the run's own tier, judge it against its baseline in the lowest tier whose `Covers` holds that tier. Give `ratchetPolicy` the covering tier numbers from `cfg.Tiers` (`gateslot.Tier.Covers`) in `newRatchetPolicy`, and look the baseline up through them in `overruns` after `baselines.Of(pkg, tier, p.now)` reports none. A covering tier runs at least the covered tier's tests, so its counts are an upper bound: exact for a package with no test of the higher tier, and lenient for any other. Keep `Of`'s answer for a package a stated rise holds open, which is no baseline in any tier. State the bound in the `# Cost ratchet` section of internal/gatecli/doc.go and in pattern/PATTERN-test-speed.md. Add one row to `TestBudgetJudgment`: a tier 0 run judged against a baseline seeded in a tier that covers it.
- `F2` (BLOCKING): A finalize run that left tests of a package out, through a farm or missing-tool skip or the gate's own watch skip, still lowers that package's least-ever counts, so a later full run of unchanged code fails with a cost finding. Fix: In `checkCosts`, fold only runs that ran the whole package. Leave out of the costs handed to `gateslot.RecordMeasurements` every package named by a `toolSkip.pkg` of `result.toolSkips`, which is still filled when the farm path calls `checkBudget` ahead of `runSkippedHere`. Fold nothing from a run whose gate-added skip names more than the held tests, that is when `len(run.skip) > len(run.held)`, since `planTierRuns` sets `run.skip` to the union of the watched and the held names. Judging such a run stays right, because a partial run only costs less. State the bound in internal/gatecli/doc.go: a package with a test that always skips on the host gets no baseline from it. Add a `TestBudgetJudgment` row of a finalize run with a tool skip whose lower cost leaves the baseline as it was.
- `F3` (BLOCKING): Sleep is sampled once a second in whole seconds per goroutine and held to the least value ever seen plus the larger of 20% and 1 s, so chance alone fails an unchanged package, and no second run confirms a cost finding. Fix: Make the sleep check outlast its sampling error, in three places. (1) In internal/gatecli/ratchet.go, replace the flat 1 s floor of `sleep seconds` with an error term that grows with the baseline, such as `3*sqrt(base+1)` seconds. (2) In `RecordMeasurements` of internal/gateslot/baseline.go, lower `SleepSeconds` only when the measured value is below the baseline by more than that same term, so the baseline no longer drifts to the luckiest run; share the term from one function in gateslot. (3) In `checkCosts`, run a touched package past its baseline once more through the `budgetRerunner` that `checkBudget` already receives, narrowed by `narrowToPackages`, and make it a finding only for measures that are past their allowance in both runs; pass the rerunner into `checkCosts`. Unverified: that the term covers sleeps correlated across parallel tests, which the re-run is there to catch. Update the floor text in internal/gatecli/doc.go, pattern/PATTERN-test-speed.md and _lym/landing/summary.md, and add a `TestBudgetJudgment` row where the re-run comes in within the baseline.
- `F4` (BLOCKING): Baselines are lowered, and a stated rise is ended, by each passing tier run of a finalize call before the call has passed and before the task has landed, so a task that cuts tests and never lands fails its siblings, and a sibling still on the old code can undo a rise its task already stated. Fix: Separate measuring from settling. In internal/gatecli, collect the costs per tier and host on the `execution` instead of calling `RecordMeasurements` in `checkCosts`, and after the lint steps of `runTest`, when the call is a finalize call with `failed.code == 0`, write them to the baseline record as the slug's pending measurement. Add a gateslot function that folds a slug's pending measurement into the baselines, and ends its rise, and call it where the run's landing is recorded: `(fz *Finalize) recordLanding` in internal/landingshed/finalize.go, which every landing path calls. Make that call ahead of its early return for nil dependencies. Drop a pending measurement older than `BaselineRaiseHold`. Unverified: how landingshed is handed the hub's gate directory, so add it as a dependency beside `Deps.RecordLanding`; and that a queue batch, whose leader gates the whole chain, settles the rises of its other members, so fold the leader's measurement for every slug of the landed prefix. Correct the sentences on when a baseline is set in the raise help, internal/gatecli/doc.go, internal/gateslot/doc.go, pattern/PATTERN-test-speed.md and _lym/landing/summary.md. Extend `TestPackageBaselines` with a pending measurement that changes no baseline until it is settled.
- `F5` (BLOCKING): `Start` overwrites an inherited GIT_TRACE2_EVENT, so `go run ./cmd/testtiming -resources` now reports zero git processes for every package that runs through tmuxkit.Main. Fix: In `Start`, when GIT_TRACE2_EVENT is already set and not empty, leave it as it is and open no socket. Have `Report` then print no cost line, so a binary whose git calls went elsewhere reports no false zero. A test binary re-executed as a helper then also sends its git events to its parent's socket, where they count. Say so in the package doc of internal/testkit/costkit/costkit.go, and have `end` unset the variable only when `Start` set it, which its `m.trace != nil` check already does. Check it with `go run ./cmd/testtiming -resources -pkg ./internal/gitkit -tags tier1`, whose git table must list git processes again.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add gate-package-ratchet --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule gate-package-ratchet --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue gate-package-ratchet --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept gate-package-ratchet` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add gate-package-ratchet --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept gate-package-ratchet` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue gate-package-ratchet` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/gate-package-ratchet`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
