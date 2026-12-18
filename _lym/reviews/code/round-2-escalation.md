---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `typing-lag-no-status-job` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (MEDIUM): At finalize the test fails when more than a tenth of its keys miss a 2 s echo, a real-time bound PATTERN-test-speed forbids where a loaded machine can reach it; the parent's ruling accepts it, but no added entry records that settlement. Fix: Leave line 479 as it is and defer the finding to the run's parent. The parent ruled: "Accept the 2 s per-key echo bound with its one-tenth miss allowance as it stands." The two choices stay (a) accept the bound, as ruled, which closes the finding once the parent's call is on the record in the form the round reads, or (b) change the fail condition at line 479 to `len(r.latencies) == 0` alone, which widens an existing limit and needs a `Loosened-Check:` trailer with a measured cause that no measurement on the branch yet gives.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The finalize marker still puts a package of about 100 s into finalize's tier 2, past PATTERN-test-speed's 60 s default budget, because keysPerCase is still 200 and the parent's ruled cut to 60 has not been made. Fix: Per the parent's ruling ("Option (b), with keysPerCase lowered to 60 rather than 80 so the package stays well under the 60 s budget: the fixer lowers keysPerCase in docs/research/reed/typing-lag/typinglag_linux_test.go and proves it with a tier 2 gate run of that one package."): in docs/research/reed/typing-lag/typinglag_linux_test.go:35 change `keysPerCase = 200` to `keysPerCase = 60`. sampleKey (keysPerCase/2) and the fail bound keysPerCase/10 at line 479 derive from it and need no edit. Then run `lym gate test --tier 2 --host local ./docs/research/reed/typing-lag -- -run '^TestTypingLag$' -v` and confirm the package's run time is under 60 s. In _lym/landing/summary.md, replace the `## To check by hand` claim that the rewritten test has not been run with the run's result, and add a line under `## What changes` saying each case now types 60 keys, so new runs are not comparable with report.md's 200-key figures. Unverified: that 60 keys lands under 60 s; the round-1 run measured about 7.5 s per 200-key case over about 12 cases, which scales to roughly 30 s plus fixed setup, but only the tier 2 run settles it.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add typing-lag-no-status-job --by parent`.
Record every other call on the run with `lym loom decision rule typing-lag-no-status-job --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept typing-lag-no-status-job` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept typing-lag-no-status-job` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/typing-lag-no-status-job`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
