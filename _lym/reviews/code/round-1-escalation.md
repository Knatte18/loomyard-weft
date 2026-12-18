---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `typing-lag-no-status-job` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (BLOCKING): The finalize marker puts a package that takes about 100 s into finalize's tier 2, past PATTERN-test-speed's 60 s default package budget, and the package has no exempt entry, so this change's own finalize fails on a quiet host. Fix: The run's parent chooses one of three, since the budget keys are guard keys a run may not write. (a) The hub orch or the operator, from the prime worktree, adds a `gate.package_budget_exempt` entry `{package: github.com/Knatte18/loomyard/docs/research/reed/typing-lag, budget_sec: 180}`, and the code stays as it is. (b) The fixer cuts the test's run below 60 s in docs/research/reed/typing-lag/typinglag_linux_test.go. The run on this tree took 97.3 to 100.2 s for about 12 cases of 200 keys, about 7.5 s a case, so lowering `keysPerCase` from 200 to 80 is the candidate; it makes new runs no longer comparable with the report's 200-key figures. That it lands under 60 s is unverified until a tier 2 run of the package measures it. (c) Drop `finalize` from the marker and accept that the test does not guard at landing, against the Goal's last step.
- `F2` (MEDIUM): At finalize the test now fails when more than a tenth of its keys miss a 2 s echo, a real-time bound that PATTERN-test-speed forbids when a loaded machine can reach it, and finalize runs it beside other packages under load. Fix: The run's parent chooses one of two. (a) Accept the bound as it stands. The study recorded p99 echo times of 90 to 900 ms with busy windows at load 11 to 56 (report.md, Verdict), so the bound sits well above what load added there. (b) The fixer changes the fail condition at line 479 to `len(r.latencies) == 0` alone and leaves the timeouts to the logged line. That widens an existing limit, so the commit needs a `Loosened-Check:` trailer, and no measurement on the branch names a cause for it.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The finalize marker puts a package that takes about 100 s into finalize's tier 2, past PATTERN-test-speed's 60 s default package budget, and the package has no exempt entry, so this change's own finalize fails on a quiet host. Fix: The run's parent chooses one of three, since the budget keys are guard keys a run may not write. (a) The hub orch or the operator, from the prime worktree, adds a `gate.package_budget_exempt` entry `{package: github.com/Knatte18/loomyard/docs/research/reed/typing-lag, budget_sec: 180}`, and the code stays as it is. (b) The fixer cuts the test's run below 60 s in docs/research/reed/typing-lag/typinglag_linux_test.go. The run on this tree took 97.3 to 100.2 s for about 12 cases of 200 keys, about 7.5 s a case, so lowering `keysPerCase` from 200 to 80 is the candidate; it makes new runs no longer comparable with the report's 200-key figures. That it lands under 60 s is unverified until a tier 2 run of the package measures it. (c) Drop `finalize` from the marker and accept that the test does not guard at landing, against the Goal's last step.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add typing-lag-no-status-job --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule typing-lag-no-status-job --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue typing-lag-no-status-job --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept typing-lag-no-status-job` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept typing-lag-no-status-job` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue typing-lag-no-status-job` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
