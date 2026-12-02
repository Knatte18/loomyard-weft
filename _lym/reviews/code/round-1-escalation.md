---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `intake-agent-guard` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (BLOCKING): The diff adds hand-written GitHub answers, a new trustServer type and /user plus author logins in boardcli's fakeInbox, where PATTERN-test-stand-ins requires recorded answers in one GitHub stand-in; the only recording kit, internal/testkit/ghrec, records pull-request scenarios only Fix: Two choices for the parent. (a) Build what is missing: extend internal/testkit/ghrec with recordings of the issue read scenarios this diff drives (GET /user, an issue and its comments with trusted, outsider and unnamed authors, a failed login read), each recorded through a tier3 contract test against a real repository, and move TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin, TestReadOpenIssues_JudgesEachIssueApart and the boardcli strand tests onto replays of them. (b) Accept the gap: record that this task extends the standing hand-written GitHub servers the inventory (docs/research/no-fake-other-modules/mail-board.md, the hubissues and boardcli rows) already lists for a later sweep.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): lym retro opens the board with the caller's StrandName but no IntakeListing, so an intake strand files and releases a task through it with neither the run-agent check nor the intake guard firing, the exact hole D5 exists to close Fix: Make the intake guard's wiring one shared filler and use it in both boards opened with the caller's strand name. Add `IntakeRecordPath(location *lymcwd.Location) (string, error)` to internal/hubgeom/dobbygeom.go, returning filepath.Join(DobbyBeamDir(prime), lymdirs.IntakeRecordName) for the prime PrimeWithoutGit resolves (hubgeom already imports lymdirs and boardengine). Move boardcli's isIntakeStrand and readIntakeListing (internal/boardcli/intakestart.go) into internal/intakeagent as exported `IsStrand(name string) bool` and `BoardListing(recordPath string) func() (boardengine.IntakeListing, bool, error)`. Call them from boardcli's PersistentPreRunE in place of the local helpers, and in retrocli.openBoard after cfg.StrandName is set: when intakeagent.IsStrand(cfg.StrandName), resolve the record path through hubgeom.IntakeRecordPath(location) and set cfg.IntakeListing. Unverified: that intakeagent importing boardengine forms no import cycle; boardengine imports neither intakeagent nor boardcli today, but the transitive imports of shuttleengine were not read.
- `F2` (BLOCKING): New hand-written stand-ins for shuttleengine and reed (intakeagent's shuttleFake, boardcli's recordShuttle) sit above the module that reaches the LLM session, which PATTERN-test-stand-ins forbids a change to add; the inventory already rules the same dobbyengine fake for removal Fix: Replace the Shuttle-interface fakes with a real runner over the shuttlefake kit. Move boardcli's intakeShuttle adapter (internal/boardcli/intakestart.go) into internal/intakeagent as a concrete type built from a *shuttleengine.Runner and a shuttleengine.ReedOps, keeping its StrandLive over shuttleengine.LiveStrandsOf; boardcli builds it from battencli.ShuttleRunner and reedengine.New as today. In internal/intakeagent/agent_test.go and internal/boardcli/intakestrand_test.go, build the runner with shuttleengine.NewRunner(&shuttlefake.Reed{}, shuttlefake.EngineSet(&shuttlefake.Engine{}), dir, dir, shuttleengine.Config{RunDir: t.TempDir(), RunTimeoutMin: 60, StartupTimeoutS: 30, Agents: shuttlefake.Agents(t)}), as internal/websterengine/runlevel_test.go:328 does, and assert the spec through the engine's recorded Prepare input. Delete shuttleFake and recordShuttle. Unverified: that Runner.Start completes over shuttlefake within tier0's budget for this package, and what strand name the fake reed gives the started strand; the tests then take the name from the returned record, not a literal.
- `F3` (BLOCKING): The diff adds hand-written GitHub answers, a new trustServer type and /user plus author logins in boardcli's fakeInbox, where PATTERN-test-stand-ins requires recorded answers in one GitHub stand-in; the only recording kit, internal/testkit/ghrec, records pull-request scenarios only Fix: Two choices for the parent. (a) Build what is missing: extend internal/testkit/ghrec with recordings of the issue read scenarios this diff drives (GET /user, an issue and its comments with trusted, outsider and unnamed authors, a failed login read), each recorded through a tier3 contract test against a real repository, and move TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin, TestReadOpenIssues_JudgesEachIssueApart and the boardcli strand tests onto replays of them. (b) Accept the gap: record that this task extends the standing hand-written GitHub servers the inventory (docs/research/no-fake-other-modules/mail-board.md, the hubissues and boardcli rows) already lists for a later sweep.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add intake-agent-guard --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling continue intake-agent-guard --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept intake-agent-guard` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add intake-agent-guard --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept intake-agent-guard` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue intake-agent-guard` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/intake-agent-guard`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
