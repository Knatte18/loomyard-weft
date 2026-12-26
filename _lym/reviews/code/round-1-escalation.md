---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `goal-project-start` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F6` (MEDIUM): The goal asks for auto to go off when the goal is reached, and nothing does it: goalWorkOf knows a reached limit and an approval that no longer stands, so a beam whose checks are all met keeps auto on until a limit or the project's end. Fix: No record says a goal is reached, and the board entry goal-evaluation owns the rule that settles it, so goalWorkOf has nothing to read. Leave the code in place and defer the finding to the run's parent, with the two choices: accept the gap here and have goal-evaluation turn auto off through goalWorkOf when it records a reached goal, or have this task build a recorded signal for a reached goal and read it in goalWorkOf.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The new subtest writes boardengine's board.json by hand, goal_approved included, which PATTERN-test-stand-ins forbids: a record of another module is written by that module's own writer. Fix: In MarkBeamTurnsAutoOnUnderAnApprovedGoal, replace the writeConfigFile call with boardengine's own writers over h.BoardDir(): load the config with boardengine.LoadConfig(configengine.Dirs{Board: h.BoardDir()}, "board"), set cfg.Path to h.BoardDir(), and with boardengine.New(cfg) upsert the project recordsGoalPair with a body that states a goal and checks in the form ParseGoal reads and with a budget; then call ApproveGoal on it, and boardengine.SetOwners with Beam and SelfDriven true. cli_integration_test.go in internal/beamcli builds its board with New, UpsertTask and SetOwners in this way, and ApproveGoal is exported and takes a board with an empty StrandName. Keep both assertions. Unverified: whether loomcli's board fixtures need a replay or skip setting for SetOwners, and that the subtest still fails once writeNewBeamSettings stops writing autonomy on.
- `F2` (BLOCKING): TestStartGoal hand-fakes the answers of boardengine, fabricengine and hubgeom through the seams Project, Marked and SetOff, which PATTERN-test-stand-ins forbids, and so no test runs the real SetOff, which is wrong (F3, F4). Fix: Take the reads from the real modules: move the rows onto a hubforge hub (the package's BeamHub registration is used by cli_integration_test.go at tier 1), make the project with boardengine's UpsertTask, ApproveGoal and SetOwners, mark the pair with fabricengine.MarkBeam, set the beam's own level with configengine.Set, and use the Project, Marked and SetOff closures hubStartGoalDeps returns. Replace only the seams that start a process or an agent, StartRun, ResolveAccount, TurnAutoOn and BringUp, with ones that record the call, and name in the test why. Keep the rows for the refusals, the rerun and the session over a beam with auto off. Unverified: whether TurnAutoOn can run for real in a test binary, since it starts a lym child, and whether the package's time budget holds the extra tier 1 work.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add goal-project-start --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule goal-project-start --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue goal-project-start --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept goal-project-start` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/goal-project-start/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/goal-project-start/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/goal-project-start/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/goal-project-start/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/goal-project-start`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/goal-project-start`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept goal-project-start` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue goal-project-start` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/goal-project-start`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
