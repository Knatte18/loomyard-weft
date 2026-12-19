---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `testtiming-redundancy-capped` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (MEDIUM): Goal item 2 asks that the cap hold on any machine, a farm host included; on a host whose user manager cannot cap a scope the cap is an 8 GiB RLIMIT_DATA on each process, which bounds neither the measurement's tree nor its swap use and kills nothing Fix: Ruling needed from the run's parent on two choices. (a) Accept the per-process data-segment limit as Goal item 2's cap on a scopeless host; the code stays as it is, and F3's wording fix states the weaker bound. (b) Build a tree-wide cap for a scopeless host; internal/proc has none today (memorycap.go#MemoryCapCoversTree reports false there, and memorycap_linux.go#runDataLimited limits each process alone), so this needs a new means in internal/proc, such as a cgroup the process can create without the user manager, which this review did not verify exists on a farm host.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A kill at the cap of a process inside the capped tree, not the capped process itself, is not reported, and when the killed process is the timing go test run the capped run splices a report with lost sections and both processes exit 0 Fix: Two changes. (1) In cmd/testtiming/redundancy.go#runPackageTimings, treat an *exec.ExitError whose ProcessState shows the go test run ended on a signal (exitErr.ProcessState.Sys().(syscall.WaitStatus).Signaled(), or ExitCode() == -1) as an error, returned as fmt.Errorf("go test: %w", err), so the capped run writes no report from partial timings; keep returning nil for an ordinary non-zero exit. (2) Report a kill anywhere in the capped tree: internal/proc/memorycap.go#RunMemoryCapped discards the treeKilled that runMemoryCappedPlatform already returns (memorycap.go:36). Make RunMemoryCapped return it as well, as (killed, treeKilled bool, err error), update the one other caller internal/testcover/runner.go:232 (runTestBinary) to ignore it, and extend RunMemoryCapped's doc comment with the treeKilled sentence RunScopedVia's carries. In runRedundancyCapped, log treeKilled beside killed and, when treeKilled is true and killed is false, return an error that names a process of the measurement killed at its memory cap of 8192 MiB, ahead of the exit-code branch. Then correct _lym/landing/summary.md line 15 to say what happens in each case: the capped process killed, no report; a process it started killed, reported as a cap kill, with the report written or not as the capped run's own error decides.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add testtiming-redundancy-capped --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule testtiming-redundancy-capped --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue testtiming-redundancy-capped --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept testtiming-redundancy-capped` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept testtiming-redundancy-capped` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue testtiming-redundancy-capped` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/testtiming-redundancy-capped`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
