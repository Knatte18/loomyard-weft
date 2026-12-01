---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-tier-run` has stopped at round 1 and is `awaiting` a decision.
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

- `F5` (BLOCKING): PATTERN-test-stand-ins: new tests hand-script other repository modules (a fake farmLease for gateslot, a scripted farm end for farmserve, a scripted caller end for farmlisten) Fix: Choose one. (a) Build what is missing: move the behaviours of `scriptedLease`, `trackedLease` and `scriptedLeaser` (internal/gatecli), of the scripted farm ends in internal/farmlisten/relay_test.go and socket_test.go, and of `connectCaller` in internal/farmserve/runsession_integration_linux_test.go to tests that drive the real listener and server, as internal/gatecli/farmrun_integration_linux_test.go does. Cases the real modules cannot be driven into, such as low free space during a run or a shortage, move to the owning package's own tests; whether every case can be provoked is unverified. (b) Accept the gap: the plan cards 8, 9, 11 and 12 ask for these fakes, while the decision record says tests drive the server and listener for real, so the parent rules whether they stay.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): lym gate red-first tier runs go to the farm, where its -overlay file of caller paths does not exist, and the failure has no local rerun Fix: In `farmRoute`, return false when the call's own words hold an overlay flag, such as `!slices.ContainsFunc(e.request.args, func(arg string) bool { return testFlagName(arg) == "overlay" })`, so a red-first call and a hand `-- -overlay=...` stay local. Add a stay-local row for it, and say so in the farm paragraph of internal/gatecli/doc.go.
- `F2` (BLOCKING): PATTERN-code-conventions: the runner mode word is declared twice, as farmserve's runnerMode and cmd/lymfarm's runMode Fix: Export one constant from internal/farmserve (`RunnerMode = "run"`), use it in `runCommands`, and define `runMode` in cmd/lymfarm/main.go as `farmserve.RunnerMode` or use the exported constant directly. cmd/lymfarm already imports farmserve.
- `F3` (BLOCKING): PATTERN-config-key-names: the new farm paragraph names the config keys shared_build and memory_mb without their full form Fix: Replace "sets neither `shared_build` nor `memory_mb`" with "sets neither `gate.tiers.<tier>.shared_build` nor `gate.tiers.<tier>.memory_mb`".
- `F4` (BLOCKING): PATTERN-child-processes log levels: a refused second farm redials about once a second and each redial logs a Warn with no state change Fix: In `hub.hold`, remember on the held farm which machine was last refused (a field of `heldFarm`, guarded by `h.mu`). Log Warn only when the refused machine differs from it, and Debug for each repeat. The state record's `Refused` can still be written as now. Extend the ASecondFarmIsClosedAndRecordedAsRefused subtest only if a log can be observed there; whether it can is unverified.
- `F5` (BLOCKING): PATTERN-test-stand-ins: new tests hand-script other repository modules (a fake farmLease for gateslot, a scripted farm end for farmserve, a scripted caller end for farmlisten) Fix: Choose one. (a) Build what is missing: move the behaviours of `scriptedLease`, `trackedLease` and `scriptedLeaser` (internal/gatecli), of the scripted farm ends in internal/farmlisten/relay_test.go and socket_test.go, and of `connectCaller` in internal/farmserve/runsession_integration_linux_test.go to tests that drive the real listener and server, as internal/gatecli/farmrun_integration_linux_test.go does. Cases the real modules cannot be driven into, such as low free space during a run or a shortage, move to the owning package's own tests; whether every case can be provoked is unverified. (b) Accept the gap: the plan cards 8, 9, 11 and 12 ask for these fakes, while the decision record says tests drive the server and listener for real, so the parent rules whether they stay.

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

- `lym loom circling continue farm-tier-run --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-tier-run` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add farm-tier-run --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-tier-run` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-tier-run` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-tier-run`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
