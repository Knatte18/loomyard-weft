---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-runner-namespaces` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F4` (MEDIUM): The -test-shared-userns flag, Options.SharedUserNamespace and launch.sharedUserNamespace force the shared-user-namespace fallback for every gatecli farm test, while the record allows that fallback only when the kernel refuses the nested namespace, so those tests no longer run the nested mode and their commands hold the server namespace's capabilities. Fix: Two choices. Keep the flag: that needs the parent's ruling that the record covers a forced fallback for the gatecli rig's low-free-space rows, whose run resizes the RAM root (internal/gatecli/farmattempt_integration_linux_test.go:49). Or drop the flag, the SharedUserNamespace option and field and the rig's argument, and move the resize out of the run into a helper the test starts in the server's user and mount namespaces (joined through /proc/<server pid>/ns/user and ns/mnt); unverified that the test process may join them.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The diff adds the same /proc/[0-9]*/cmdline scan twice, as farmkit.ProcessesNaming and as farmserve's own processesWhere, against PATTERN-test-isolation's rule that shared test support lives once in a kit and is never duplicated per package. Fix: In internal/testkit/farmkit/farmkit.go add an exported ProcessesWhere(t testing.TB, holds func(argv []string) bool) []int that holds the /proc scan now in processesWhere (split cmdline on NUL after trimming the trailing NUL, skip unreadable or empty entries). Rewrite ProcessesNaming as a call to it with a predicate that reports whether strings.Join(argv, "\x00") contains marker. Delete processesWhere from internal/farmserve/runsession_integration_linux_test.go and call farmkit.ProcessesWhere at its call sites there and in checkHeldUnpackLetsACancelThrough and checkLostClientsRunEndsBeforeTheNextGrant (the file is package farmserve and namespace_integration_linux_test.go in the same package already imports farmkit). In internal/farmserve/export_linux_test.go drop the ProcessesWhere alias and have runner_integration_linux_test.go call farmkit.ProcessesWhere directly.
- `F2` (BLOCKING): RunInit starts the commands process and waits for it through a raw syscall.Wait4(-1) loop, never cmd.Wait or proc.Reap, which PATTERN-child-processes names as the only ways a starter waits; no commit of the range carries a Pattern-Departure trailer for it. Fix: Keep the wait4(-1) loop, since the record asks the init to reap every orphan of its namespace and a cmd.Wait beside it would lose statuses to that loop. Make the fix commit carry the trailer 'Pattern-Departure: PATTERN-child-processes' followed by the reason: the runner is its PID namespace's init and must reap every orphan with wait4(-1), which steals the status cmd.Wait would read, so the init waits for the commands process through that loop. Add one line to reapUntil's doc comment saying it is the commands process's only wait.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue farm-runner-namespaces --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-runner-namespaces` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add farm-runner-namespaces --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-runner-namespaces` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-runner-namespaces` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-runner-namespaces`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
