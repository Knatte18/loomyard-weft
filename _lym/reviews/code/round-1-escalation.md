---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `tent-policy-probe` has stopped at round 1 and is `awaiting` a decision.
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

- `F5` (MEDIUM): A directory is probed at its own path alone, so a write grant on a subdirectory or file beneath a guarded directory, such as one plugin's install directory or hooks/pre-commit, goes unseen, though the goal asks whether the session can write the plugin tree and the hooks. Fix: Two choices for the parent. Accept the gap: keep the probe at the directory's own path and say in the study's outcome, the README entry and the shuttleengine package doc that a grant beneath a guarded directory is not detected. Or build the walk: have probeScript test every directory beneath a guarded directory (find "$p" -type d), and every regular file there by append, reporting the guarded path when any is writable; the plugin tree's cache can be large, so the check's time on a real account must be measured against checkTimeout before it lands.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A missing config.worktree in a git dir the session must write is always reported writable, so every tented launch in a linked worktree is refused, and the refusal's way forward cannot clear it. Fix: In guardedPaths, after taking geometry.ProgramPaths(), drop the worktree config path (filepath.Join(geometry.GitDir, "config.worktree"), named through dotgit, e.g. by exporting a helper or having ProgramPaths take the existence check) when os.Lstat reports it does not exist. The ground for this: git reads that file only once the common config, which stays guarded, turns extensions.worktreeConfig on, so a missing file runs nothing while the guarded config is read-only. Keep probing it when it exists, where tenter's read_only mount can cover it. Update ProgramPaths' doc line "A path may not exist" and the summary to match. Add a row to TestRunner_StartsSessionsInTenter (or assert in the existing hub row) that a worktree whose git dir has no config.worktree does not hand that path to the check, and drop the two config.worktree entries from that row's wantGuarded where the fixture creates none. Unverified: that every hub policy grants write on the worktree's git dir; the task worktree's git dir loomyard/.git/worktrees/tent-policy-probe holds index, HEAD and COMMIT_EDITMSG written by commits, so a committing session needs it.
- `F2` (BLOCKING): The restart checks pass Launch{}, so a writable engine path is found only after stopForRelaunch has ended the session; the run then ends as died, or the orch watcher ends, against the docs that nothing is stopped for a refused restart. Fix: Record the launch's guarded paths in the run's record and probe them before anything is stopped. Add a field GuardedPaths []string, with the json tag guarded_paths,omitempty, to RunState in internal/shuttleengine/rundir.go beside Tented, set it from the launch everywhere Tented is set from a launch (the initial launch's record in run.go, relaunch.go:85, the updateRelaunchRecord closure at accountrelaunch.go:277, and the Open path's record if it writes one). In TentingChanged pass Launch{GuardedPaths: state.GuardedPaths} and in tenterAcceptsRestart pass Launch{GuardedPaths: run.state.GuardedPaths} (read under recordMu) instead of Launch{}. Revert the doc lines that say the engine's own paths are probed at the restart's launch, so the TentingChanged, tenterAcceptsRestart, restartOnTentingChange and doc.go restart paragraph all state that a refusal or a writable guarded path leaves the session running. Add a row to TestRunner_TentingChanged whose run record names a guarded path the check reports in Writable, wanting false and an error naming that path. An older record without the key probes lym's own paths only, as now.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add tent-policy-probe --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule tent-policy-probe --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue tent-policy-probe --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept tent-policy-probe` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add tent-policy-probe --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept tent-policy-probe` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue tent-policy-probe` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/tent-policy-probe`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
