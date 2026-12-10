---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `tenter-config-dir-in-bolt` has stopped at round 1 and is `awaiting` a decision.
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

- `F8` (MEDIUM): The record's line that what is the same for the hub moves from the local grants file into _tenter/ has no change: the area still builds its rules from the machine-local area-<hub key>.grants.yaml, the machine-locality the entry's What was seen names Fix: Defer to the run's parent, who decides between two choices. First, accept that the move is the operator's hand edit of _tenter/ and that the area keeps its own grants file; then the record needs a ruling that says so. Second, build the area reading the hub-wide part of its grants from _tenter/ in Bolt, which widens this run into internal/areaengine.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A tenting restart stops the session before tenter's check start runs, so a refused start (such as a switch turned on over an unapproved _tenter/) kills every idle run's session and ends the run as died, and removes the orch's strand and ends its watcher, instead of a stop that waits for the operator Fix: Run tenter's check before anything is stopped. Extract from Runner.launchWithTenter (internal/shuttleengine/tenter.go) the part that resolves tenting.ForAgent and runs the check into a Runner method that returns the Check or the refusal error. In Run.restartOnTentingChange, when want is true, call it before run.relaunchUnderAccount. On an error matching tenting.ErrRefused, or any other check error, leave the session running and restart nothing. Log the refusal with confinement.ApproveLine() once per episode through watch.failures, send it once through run.runner.notifier when one is set, and compare again after tentingCheckEvery. In Runner.TentingChanged, which the orch watcher asks, return the same refusal as an error when a launch now would run inside tenter and the check refuses, so orchengine's restartOnTentingChange logs it through w.tenting.failures and never calls Resume, which removes the orch's strand in orchcli relaunchStrand before launching. Add a row to TestWait_UsageLimitSwitchRelaunchesInTheRun (internal/shuttleengine/accountrelaunch_test.go) where withTenterCheck answers a refusal: the run keeps waiting and no RelaunchStrand call is made. Unverified: that the fixture's check seam reaches this new pre-check path; wire it through r.tenter.check as launchWithTenter does.
- `F2` (BLOCKING): The Wait restart has no capability guard, so a switch change stops a run whose engine cannot resume (codex has no SessionResumer) or whose record holds no SessionID, then relaunchSpec fails and endFailedRelaunch ends the run as died Fix: In Run.restartOnTentingChange, before probing idleness, return without restarting when run.state.SessionID is empty or run.engine does not implement SessionResumer (the capability checkResume in crashresume.go requires). Log that case at Debug once per run, never at each tick. Note it in the shuttleengine doc.go paragraph on the switch, beside 'A session opened with no run record is not compared'. Only claudeengine implements CheckResume (internal/shuttleengine/claudeengine/resume.go).
- `F3` (BLOCKING): The record's rule that Bolt's .git/hooks and .git/config are read-only in every confinement is not reachable from _tenter/, because Bolt's .git is a file whose gitdir points into the weft repository's common dir and no placeholder names that directory, so the summary's route through the bolt placeholder cannot protect them Fix: Add a placeholder constant in internal/tenting/tenting.go, such as PlaceholderBoltGitCommonDir = "bolt_git_common_dir". In ForAgent, when the grants file declares it and boltDir is not empty, set it to dotgit.Read(boltDir).CommonDir, failing as the git_common_dir branch does. Add a TestForAgent row for it whose Bolt checkout holds a .git file pointing at a separate common dir. Name the placeholder in the shuttleengine doc.go and docs/overview.md sentences that list the machine paths, and in template.yaml's tenting comment. Correct _lym/landing/summary.md's Bolt's git files bullet: the operator's read_only entries name ${bolt_git_common_dir}/hooks and ${bolt_git_common_dir}/config.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add tenter-config-dir-in-bolt --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule tenter-config-dir-in-bolt --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue tenter-config-dir-in-bolt --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept tenter-config-dir-in-bolt` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add tenter-config-dir-in-bolt --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept tenter-config-dir-in-bolt` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue tenter-config-dir-in-bolt` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/tenter-config-dir-in-bolt`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
