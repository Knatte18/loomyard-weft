---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `host-step-one-confinement` has stopped at round 1 and is `awaiting` a decision.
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

- `F1` (BLOCKING): A process a confined git starts can forge the runner's answer line through the shell's stdout in /proc, so the host acts before that git ends and its leftovers outlive it past the host's post-add gitlink check. Fix: The answer channel cannot be made safe from inside the confinement: the shell's fd 1 is reachable via /proc/<shell pid>/fd/1 (grants.yaml grants /proc read, and Landlock does not restrict pipefs), and a git's child finds the shell as its git's parent. Offer the parent two choices. (a) Accept the gap: a process started by a confined git (the policy's own example is a filter an embedded repository's config names) can answer "git-run-N 0" early. The host then reads its git-run-N.out and goes on while that git and the process still run. In stageThroughCopy (internal/fabricengine/hostgit.go) that process can pre-write git-run-(N+1).out and forge the next answer, which passes the after-add refuseGitlinks. It can then change the index copy before replaceIndex. (b) Restore an end-of-git signal no confined process can write for the add of a stage: run StageIntoIndex and StageUpdateIntoIndex, in stageThroughCopy and in the records stage in internal/fabricengine/hostrecords.go, through their own wrapper start with gitexec.RunWrapped and h.confinement.Wrap. The start's exit and the end of its PID namespace then mark the add's end. A stage step would then start tenter twice, so the acceptance line on one start would need the parent's amendment. Unverified: whether any other confined git a host step runs can start a program, given the overrides in gitexec's confinedArgs.
- `F3` (MEDIUM): The acceptance line asking for internal/fabricengine within 30 s from one after run is not shown met. The one allowed after run failed and ran code before c0798138 changed the kill line. The per-test figures therefore come from code the range has since changed, and the record allows no further repeats. Fix: Leave the code and the summary's figures as they stand and defer to the run's parent. The parent either allows one more foreground `lym gate test --host local --tier 2 ./internal/fabricengine` on HEAD as the after figure, or accepts the 30 s line as unmeasured on the current code.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A process a confined git starts can forge the runner's answer line through the shell's stdout in /proc, so the host acts before that git ends and its leftovers outlive it past the host's post-add gitlink check. Fix: The answer channel cannot be made safe from inside the confinement: the shell's fd 1 is reachable via /proc/<shell pid>/fd/1 (grants.yaml grants /proc read, and Landlock does not restrict pipefs), and a git's child finds the shell as its git's parent. Offer the parent two choices. (a) Accept the gap: a process started by a confined git (the policy's own example is a filter an embedded repository's config names) can answer "git-run-N 0" early. The host then reads its git-run-N.out and goes on while that git and the process still run. In stageThroughCopy (internal/fabricengine/hostgit.go) that process can pre-write git-run-(N+1).out and forge the next answer, which passes the after-add refuseGitlinks. It can then change the index copy before replaceIndex. (b) Restore an end-of-git signal no confined process can write for the add of a stage: run StageIntoIndex and StageUpdateIntoIndex, in stageThroughCopy and in the records stage in internal/fabricengine/hostrecords.go, through their own wrapper start with gitexec.RunWrapped and h.confinement.Wrap. The start's exit and the end of its PID namespace then mark the add's end. A stage step would then start tenter twice, so the acceptance line on one start would need the parent's amendment. Unverified: whether any other confined git a host step runs can start a program, given the overrides in gitexec's confinedArgs.
- `F2` (BLOCKING): Under tenter's freeze verb, a missing or unapproved host git policy at OpenHostGit, OpenHostRecordsGit or OpenHostGitFor (every kind but a stage or a commit) now fails as a *FreezeRefusedError with no args. It no longer gets the HostGitRefusal that PATTERN-tent-git-writes requires. Fix: In openHostGitAt (internal/fabricengine/hostgit.go), map a failed host.runner.Start() to tenting.HostGitRefusal(h.confinement.ConfigDir) for the freeze case as well. tenting's refusedStatus 125 equals gitexec's freezeRefusedStatus 125, so Runner.endedShell (internal/gitexec/runner.go:182) returns &FreezeRefusedError for a refused tenter start under the verb, and asRefusal maps only a *GitError with ExitCode == tenting.RefusedExitStatus. Extend HostGit.asRefusal to also map an errors.As *gitexec.FreezeRefusedError whose Stderr holds tenter's refusal of the policy; tenter's refusal line is unverified, so read it from tenter v0.10.0's approval refusal before keying on it. Or make the open's refusal check a start outside the freeze verb, as checkHostGitStart did. The second path adds a tenter start per step, which the acceptance line forbids, so prefer the first.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add host-step-one-confinement --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule host-step-one-confinement --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue host-step-one-confinement --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept host-step-one-confinement` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement/_lym/reviews/code/round-1-bouncer-verdict.md`.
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
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept host-step-one-confinement` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue host-step-one-confinement` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/host-step-one-confinement`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
