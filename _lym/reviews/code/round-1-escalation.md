---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `setup-context-cuts` has stopped at round 1 and is `awaiting` a decision.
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

- `F1` (BLOCKING): Rank 9 ships includeGitInstructions false without the one-launch check the amended entry requires before relying on an untested mechanism, and rank 3 was left out with that same check never made Fix: This needs the run's parent, since no task session can start a Claude session to check a mechanism. The entry says: "check it in one launch before relying on it; a cut whose mechanism does not work is left out and named in the change description". The change description's Design decisions say rank 9 "relies on Claude Code's documentation alone" and rank 3 "no session could be launched here to check it". There are two choices. (a) The parent has one launch made that checks both mechanisms: whether includeGitInstructions false drops the git status block, and whether a permissions.deny entry such as Agent(Explore) drops that type from the agent listing. The change description then names the outcome, and rank 3 is made or left out by it. (b) Leave rank 9 out until such a launch: remove the IncludeGitInstructions field and its comment from settingsDoc in internal/shuttleengine/claudeengine/settings.go, the paragraph in doc.go, the assertion and doc line in settings_test.go (TestPrepare_AdvisorAndContextCapReachSettings), and the key from testdata/settings-golden.json. Then name rank 9 beside rank 3 as waiting on the launch, in _lym/landing/summary.md and in the outcome of both docs/research/tokens/setup-context-2026-12-09/report.md and docs/research/README.md.
- `F2` (MEDIUM): Rank 11 is among the ranks the amended entry asks to make, yet no change makes it, and no ruling records the omission Fix: This needs the run's parent. The entry asks for "ranks 2, 3, 4 and 6 to 12", described as lying in lym's hands. The writer left rank 11 out because the nicknames text is a repository-layer heddle entry, hub data rather than repository code, and the board session also reads it (summary.md, Design decisions). A task session cannot move a hub's heddle entry. There are two choices. (a) The parent or operator moves the nicknames entry off the agents-file target for run worktrees, through lym heddle set on the hub, outside this diff. (b) The parent rules rank 11 out. Either way, the outcome text in report.md and docs/research/README.md stays as written or is updated to match the call.
- `F6` (LOW): Rank 4 names code-bouncer-judge alone, but the one RoleJudge directive also drops the inlined PATTERN index from the Plan, Discussion and Harden Bouncer judges, a reach the answer key does not license Fix: This is a choice the author must make. (a) The parent rules the wider reach in, as the change description's Design decisions already argue. (b) Keep the overview for every judge but the Code-Bouncer's. Give internal/pattern a new role, such as RoleCodeJudge, with its own stencil carrying the pointer form. Restore pattern-directive-judge.md to its inlined form at the merge base. Have the Code-Bouncer row's judge pass ask for the new role, which needs a per-row choice in shedadapters' Bouncer config that this review did not trace.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Rank 9 ships includeGitInstructions false without the one-launch check the amended entry requires before relying on an untested mechanism, and rank 3 was left out with that same check never made Fix: This needs the run's parent, since no task session can start a Claude session to check a mechanism. The entry says: "check it in one launch before relying on it; a cut whose mechanism does not work is left out and named in the change description". The change description's Design decisions say rank 9 "relies on Claude Code's documentation alone" and rank 3 "no session could be launched here to check it". There are two choices. (a) The parent has one launch made that checks both mechanisms: whether includeGitInstructions false drops the git status block, and whether a permissions.deny entry such as Agent(Explore) drops that type from the agent listing. The change description then names the outcome, and rank 3 is made or left out by it. (b) Leave rank 9 out until such a launch: remove the IncludeGitInstructions field and its comment from settingsDoc in internal/shuttleengine/claudeengine/settings.go, the paragraph in doc.go, the assertion and doc line in settings_test.go (TestPrepare_AdvisorAndContextCapReachSettings), and the key from testdata/settings-golden.json. Then name rank 9 beside rank 3 as waiting on the launch, in _lym/landing/summary.md and in the outcome of both docs/research/tokens/setup-context-2026-12-09/report.md and docs/research/README.md.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add setup-context-cuts --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule setup-context-cuts --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue setup-context-cuts --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept setup-context-cuts` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add setup-context-cuts --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept setup-context-cuts` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue setup-context-cuts` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/setup-context-cuts`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
