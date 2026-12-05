---
round: 2
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `full-triage-agent` has stopped at round 2 and is `awaiting` a decision.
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

- `F12` (BLOCKING): Two added entries settle the release in opposite ways. The parent's entry "The triage agent leaves its tasks draft; the orch sets depends_on and releases" drops every release (path c). The arbiter's later entry "The orch keeps depends_on; the triage agent releases only a task that needs none" keeps path (a)'s one-write release. Only the parent can withdraw an added entry, so the record holds both. Fix: For the parent: choose (1) keep the arbiter's entry and withdraw the path-(c) entry with lym loom decision replace, folding the remaining added entries into D3, D4 and D5; or (2) keep path (c) and withdraw the arbiter's entry's release, after which the writer drops the release from the Goal, D3, D4, D5, the Constraints bullet at lines 218-222 and the boardengine acceptance pass row at line 253, and F10 lapses.

### BLOCKING findings of the round's review

- `F10` (BLOCKING): D5's release path keys on "a null status", but a note loaded as a note already has a nil status, so the board cannot tell a create write that releases from one that leaves the task draft; every task the triage strand makes without naming a status is released, or refused in a live project. Fix: In D5's create-write bullet (decision-record.md:131-133), state the signal the board judges by: the board passes a task created from a listed note to applyDraftRule as released only when its status after the write is nil, and a status the write sets to the empty string or to draft keeps it draft. In D4 (lines 87-92), have every create write name the task's status: null to release a task the release test allows, and "" to leave any other task draft, including a task a merge moves into a live project through the removed note's project (Store.MergeTasks, internal/boardengine/store.go:1258-1262). State that a create write naming no status reads as a release, so the guard refuses it in a live project. In the boardengine acceptance criterion (line 255), make the live-project pass row read: a single-note upsert to a darn task in a live project with status "" passes and reads draft; add to the refused list a create write in a live project that names no status. Evidence for the record: a note's loaded status is nil (TestDraftStatus row "a note upserted to a task with a null status reads draft", internal/boardengine/draft_test.go:62-68), applyDraftRule reads only the after status and the loaded kind (internal/boardengine/draft.go:34-45), the Board write path sees the store after the mutation and not its payload (internal/boardengine/board.go:159-177), and lym board set-status documents that an empty string on a task gives draft again (internal/boardcli/cli.go:885). Unverified: that ApplyPatch on a note stores a payload status of "" as a non-nil empty string rather than nil; the fixer cites it only after reading ApplyPatch in internal/boardengine.
- `F11` (BLOCKING): The decision text is not aligned with the arbiter's added entry. D4 still puts depends_on in the upsert and sets it by the module-label rule, D5 lets depends_on change, D3 and the Goal release with no waits-on-nothing test, and the Auto-mode depends_on assumption and the Open risks entry still stand. Fix: Apply the alignment the entry titled "The orch keeps depends_on; the triage agent releases only a task that needs none" lists. Goal line 7: the agent releases each task that waits on nothing. D3's triage-agent-darn row (line 72): the same. D4 line 88: drop depends_on from the upsert. D4 line 90: replace it with the release test (no running or released task carries one of the task's module labels, and none of its notes waits on another board entry), read from lym board list. D4 line 92: name that test as the release condition. D5 line 121: drop depends_on from the fields that may change. D5 line 137: add a depends_on set to the refused changes. D5's release clause (131-133) and Bound (141): name the test as a prompt rule the orch overrides through the digest. Remove the Auto-mode bullet at line 226 and the Open risks bullet at lines 234-237. Add a create write that sets depends_on to the boardengine refused list (line 256).
- `F12` (BLOCKING): Two added entries settle the release in opposite ways. The parent's entry "The triage agent leaves its tasks draft; the orch sets depends_on and releases" drops every release (path c). The arbiter's later entry "The orch keeps depends_on; the triage agent releases only a task that needs none" keeps path (a)'s one-write release. Only the parent can withdraw an added entry, so the record holds both. Fix: For the parent: choose (1) keep the arbiter's entry and withdraw the path-(c) entry with lym loom decision replace, folding the remaining added entries into D3, D4 and D5; or (2) keep path (c) and withdraw the arbiter's entry's release, after which the writer drops the release from the Goal, D3, D4, D5, the Constraints bullet at lines 218-222 and the boardengine acceptance pass row at line 253, and F10 lapses.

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
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/reviews/discussion/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/reviews/discussion/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/full-triage-agent/_lym/reviews/discussion/round-2-bouncer-verdict.md`.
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
