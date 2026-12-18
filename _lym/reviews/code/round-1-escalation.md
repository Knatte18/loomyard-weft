---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `beam-stop-strands-runs` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F5` (LOW): The change description admits that a run whose dead loop was reported failed before the next dobby's pass stays halted. The Goal, that a run a beam stop ended is resumed by the next dobby, names no such exception. Fix: Two choices for the run's parent. (a) Accept the gap: keep the code, and the summary's last Design decisions bullet stays as the record of it. (b) Build the missing path: have the next dobby's pass pick up a run whose status is failed with a ResumeStopCause error and re-step it as the driver's resume_stop row does. Unverified: which call reports a dead loop before a dobby pass, and so how reachable the gap is. I did not trace the callers of RunUntilStop outside the driver.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The Run process owner rule names the only runproc functions that may end or signal a run's processes, and SuspendRole, which orchcli's endDobby now signals through, is not among them. Fix: In pattern/PATTERN-child-processes.md under `## Run process owner`, add `SuspendRole` to each list of allowed ends: the `Rule:` line (line 34), the body sentence after it (line 37), the bullet that opens with `End`, `EndSparing`, `EndRole`, `EndRecord` and `EndSubject` end the processes an owner holds (line 45), and the `### Enforcement` review bullet (line 64). In that bullet list, add one sentence saying that `SuspendRole` ends like `EndRole` and its end notices mark the end as one the ended runs' next driver resumes. PATTERN.md's one-line entry for PATTERN-child-processes names no function list, so it needs no edit.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add beam-stop-strands-runs --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule beam-stop-strands-runs --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue beam-stop-strands-runs --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept beam-stop-strands-runs` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept beam-stop-strands-runs` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue beam-stop-strands-runs` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/beam-stop-strands-runs`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
