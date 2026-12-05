---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `full-triage-agent` has stopped at round 1 and is `awaiting` a decision.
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

- `F6` (MEDIUM): The Open risks question is a real parent decision: the entry's operator decisions keep "overlap and depends_on" with the orch, its Idea has the agent release tasks, and D4 sets depends_on and releases. F1's release mechanics bear on the choice. Fix: For the parent: choose (1) keep D4, with the agent setting depends_on by the module-label rule and releasing, and the orch overriding through the digest; or (2) the agent makes draft darn tasks with no depends_on and the orch sets depends_on and releases them in its Releasing notes pass. Note for the parent that F1's path (c) is the same mechanism as choice (2). The writer then aligns D4, D5, the Goal and the Auto-mode assumption on depends_on with the choice.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D4's one-write create and release rests on a false premise: the board drafts a task made from a note even when the same write sets a null status, and D5 refuses any later release, so the triage agent can never release a task. Fix: Rewrite D4 (the create-write bullet and the release bullet), D5 (the create write's release clause and the refusal of a release of a task the write did not create) and the first pass row of the boardengine acceptance criterion around one chosen release path. In D4 or Constraints, state the observed fact and its pin: `applyDraftRule` in internal/boardengine/draft.go drafts every entry loaded as a note that a write leaves a task with an empty status, and `TestDraftStatus` in internal/boardengine/draft_test.go pins it with the row "a note upserted to a task with a null status reads draft"; the row "a merge whose set_status sets null releases a task" seeds a task that already exists. Then pick one path. (a) A board change: the triage strand's create write that sets a null status on the task it creates passes that slug to `applyDraftRule` as released, as a raddle promote does in `Board` write path (internal/boardengine/board.go:161-177), for that strand only; D5 states that bound. (b) A second write: D5 lets the strand release a draft darn task whose slug the triage record lists as one it created, and the dobby or the guard records that slug. Under this path, state who writes the record, since the agent writes only its report. (c) The agent leaves every task draft and the orch releases it, which also fits the Open risks reading that the orch keeps `depends_on`. Under (c), drop the triage-agent-darn row's release from D3's text and the release from the Goal. Update the boardengine acceptance row to the chosen path's outcome.
- `F2` (BLOCKING): D5's create write checks only the kept note for outsider_text, so a merge that folds in a listed note that gained outsider_text after the listing yields a task carrying the outsider mark that the agent may release; no board guard keeps such a task from release. Fix: In D5's create-write bullet, add that every note the write removes must be loaded without outsider_text, as the kept note must, and that a write whose created task carries outsider_text is refused, with the way forward to leave the bundle a note. Extend D5's Bound to say no released task carries outsider text. Add to the boardengine acceptance criterion's refused list: a merge that removes a listed note carrying outsider_text. Evidence for the record: `Store.MergeTasks` sets OutsiderText on the kept entry when any removed entry carries it (internal/boardengine/store.go:1275, 1296-1300), and an intake fold marks an existing note (internal/boardengine/intake.go:155).

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add full-triage-agent`.
The verbs that record the segment's outcome:

- `lym loom circling continue full-triage-agent` for a round over the amended record
- `lym loom circling accept full-triage-agent` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add full-triage-agent --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept full-triage-agent` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue full-triage-agent` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
