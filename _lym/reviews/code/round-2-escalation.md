---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `host-step-one-confinement` has stopped at round 2 and is `awaiting` a decision.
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

- `F2` (MEDIUM): The acceptance line asking for internal/fabricengine within 30 s still has no after figure from a passing run of the current code. The parent has since allowed one such run, once the review rounds are done. Fix: Leave the figures as they stand and defer to the run's parent, who holds this finding. The arbiter ruled: "Accept the gap: the 30 s line stays without a passing after figure, no further measurement run is made". The parent ruled later: "Allow one foreground lym gate test --host local --tier 2 ./internal/fabricengine on the final head as the after figure, run once the review rounds are done; no other repeats." Do not make that run during the review rounds. Once it is made, its figures replace the After column and the text that calls it a failing run of earlier code.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A process a confined git starts can still forge the runner's answer line through the shell's stdout in /proc, so a stage can pass the post-add gitlink check while its add still runs. Neither ruling on this finding is built at HEAD. Fix: Build what the two rulings ask. The parent's, the later one, says: "Take (b): run the stage adds (StageIntoIndex, StageUpdateIntoIndex, in stageThroughCopy and the records stage) through their own wrapped tenter start, so the end of that start marks the add's end; a stage step may start tenter twice, every other step once." The arbiter's says: "Runner makes a fresh random secret for each shell start and writes it as the first line on the shell's stdin, before the ready line; the shell reads it into an unexported variable, never in argv, the environment or a file; every request line and every answer line carries it; the shell exits non-zero on a request line without it, before running any script, and the host treats an answer without it as a broken runner". They differ on the stage adds alone, where the later parent ruling governs; the secret covers every answer and is not withdrawn. (1) internal/fabricengine/hostgit.go: gitexec.RunWrapped no longer exists, so add a HostGit method that makes a second runner with gitexec.NewRunner(h.confinement.Wrap, h.confinement.KeptEnv, h.worktree, h.stageDir, h.confinement.StartLimit()), runs the add on gitrepo.NewThroughRunner(h.worktree, thatRunner), and joins the add's error with that runner's Close. Close waits for the start to exit. Use it for the add in stageThroughCopy, reached from Stage and StageUpdate, and for StageIntoIndex in treeOverTip (internal/fabricengine/hostrecords.go). Each Close must return before the refuseGitlinks that follows. Leave h.runner running during the add: under the freeze verb a fresh hold refuses on the index.lock stageThroughCopy holds, while one that shares a live hold skips the directories already searched. (2) internal/gitexec/runner.go: build the secret as the arbiter words it, in runnerScript, startOnce and exchange. (3) Runner's doc comment: state, as the arbiter asks, that the secret relies on the kernel refusing a git's child the shell's memory, as Yama's ptrace_scope of 1 or more does, and on tenter's PID namespace for the kill. (4) Extend NoProcessAConfinedGitLeavesOutlivesThatGit's test in internal/fabricengine/broadhostgit_linux_test.go, or the runner test in internal/gitexec/wrapped_unix_test.go, so that a git's child writing a forged answer to the shell's /proc fd 1, and one writing a forged request to its fd 0, each make the step fail. (5) Correct the start count in the HostGit doc, OpenHostGitFor's doc, internal/fabricengine/doc.go and _lym/landing/summary.md. In the summary also drop the claims that NewConfined keeps its behaviour and that TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides gains a case, since both names are gone. Unverified: whether any confined git other than a stage's add can start a program.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add host-step-one-confinement --by parent`.
Record every other call on the run with `lym loom decision rule host-step-one-confinement --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept host-step-one-confinement` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add host-step-one-confinement --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept host-step-one-confinement` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
