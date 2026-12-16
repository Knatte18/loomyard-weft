---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `autonomy-full-module` has stopped at round 1 and is `awaiting` a decision.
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

- `F25` (MEDIUM): D8 has the module promote and release nothing, while the entry's `Decided by the operator` section lists promote and release among the verbs the module works through; only the run's parent can settle the departure. Fix: The parent chooses one. Accept D8: the triage agent the module starts promotes and releases, the orch judges every other draft, and the Open risks line goes. Or keep the entry's wording: the module itself runs the promote and release verbs, and D4's `release-draft` cell at `full`, D8's release bullet and its bound name the mechanical test a draft must pass.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D5's takeover loses questions in flight: the orch's reply to an old forward goes to the AUTONOMY mailbox after the one-time drain, and creel lets only the holder AUTONOMY answer, settle or mark the taken-over originals. Fix: In D5, replace the one-time drain. State that the run relay keeps a creel client signed AUTONOMY beside its own for as long as the taken-over record holds an entry, reads that mailbox on every tick until then, and answers, settles and marks the taken-over originals under that name. State that a run's post an older binary still sends to AUTONOMY is handled the same way, and for how long after the last entry is gone the mailbox is still read. State that the autonomy module writes no tick record at the old path `autonomy/tick.json`, since an older binary's orchroute reads it as a live relay. State that the record's `Offered` and `Pending` maps go to the autonomy module, so it offers no standing draft again. Extend the D5 acceptance criterion with a reply that arrives after the first tick.
- `F2` (BLOCKING): D8 has the dobby conclude the triage agent from a record naming only the strand and the notes, but the conclusion also needs the marks, sweep flag, level, deadline, directory, waits and owed hand-on that today's state entry holds. Fix: In D8's Triage bullet, state what the verb's payload and the triage record carry: the notes with their new and due marks, the sweep flag, the line's level, the strand's GUID and name, the start time, the deadline, the attempt directory, the release flag, each note's waits, and the owed hand-on once the agent ended. State that the verb refuses while any record is unconcluded, not only while its strand is live, so an owed hand-on is never overwritten. State that the dobby concludes an agent an older build left in the state record's triage-agent entry. Add both cases to the D8 `dobbyengine` criterion.
- `F3` (BLOCKING): `lym board triage start` states no bound on its caller, the cell it needs or the notes it takes, so a run's agent can have a task made and released from its own note, which the board refuses that agent. Fix: In D8, state the verb's bound: it refuses a run agent's session, as boardengine.IsRunAgentSession judges it; it refuses unless `note-to-task` answers `module` at the notes' level, and says what an orch or the operator gets who calls it at `halts`; and it reads each listed note again and refuses one that is no open note under the worktree's beam, is a Sketch, is parked, carries outsider text or `triage_skip`, is a feature note the operator keeps, or is titled `Decision for <slug>:`. Say what the verb can let through within that bound. Add the caller and cell refusals to the one `boardcli` test D8 asks for.
- `F4` (BLOCKING): D8 builds the triage prompt from the rows at the worktree's level while D4 binds the release to the line's level, so a place that keeps `release-draft` with the operator can have its tasks released. Fix: In D8, replace `its prompt built from the rows at the worktree's level` with a per-note reading. The prompt's writes and the record's release flag are read at each listed note's own level and cell overrides, and the release opens only where `release-draft` answers `orch` for every listed note and, for a line of several notes, for the project bundled fixes go to, as `triageReleases` in internal/dobbyengine/triage.go decides today. Make D4's sentence on the release say the same.
- `F5` (BLOCKING): D10's fold reaches only the hub base file, so a beam's own `task-from-note@full: operator` reads as unset after the upgrade, the module takes the step, and every later beam config write there is refused. Fix: In D10, state that the fold and the drop of removed cells also run on each walked worktree's tracked beam.yaml, on every walk, committed with that worktree's reconcile, beside the value rename `RenameWorktreeValues` does today. State that a cell of a removed row or of the level `off` that a file still holds is skipped and blocks no config write, as `removedAutonomyRows` in internal/dobbyengine/autonomycells.go does for a dropped row. Add a beam worktree's beam.yaml holding `task-from-note@full: operator` to the D10 criterion. Note that of the folded rows only `task-from-note` takes an override today.
- `F6` (BLOCKING): D2 rests the knock-off on a false premise: SlackReach does not gate today's post, it only decides whether the orch also gets the line, so gating on it leaves a standing stall told to no one while the slack button is off. Fix: In D2's `knock-off` bullet, drop `the same check that gates today's post at full` and state today's behaviour: the post always goes out, and while the orch's slack button is off or unreadable the same line also goes to the orch. Either keep that at every level, or state the gate as new and say that a stall whose check fails is recorded as posted and its line goes to the orch. Correct the Constraints line on the combined result with `stall-watch-fixes`, which repeats `wherever SlackReach holds`.
- `F7` (BLOCKING): D2's claim that the budget rules never overlap is false: `budget-accept` accepts a round over open BLOCKING findings the fixer deferred, the very round `blocking-escalate` hands on, and a clean round past its budget is accepted by the Bouncer, not the arbiter. Fix: In D2, replace the arbiter bullet and the rationale sentence on the two rules with what the code does. The Bouncer itself accepts a clean round past its budget, and a budget escalation reaches the arbiter only over an open BLOCKING finding, a red gate or an unreadable input. Then decide and state the one open case, today open at `halts` and closed at `full`: whether the arbiter may accept a round whose every open BLOCKING finding the fixer report defers. State that the segment's one continue past a spent budget stays. Reword the D2, D3 arbiter criterion to match, since no clean round reaches the arbiter at cause budget, and name the deferred case in it.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add autonomy-full-module`.
The verbs that record the segment's outcome:

- `lym loom circling continue autonomy-full-module` for a round over the amended record
- `lym loom circling accept autonomy-full-module` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add autonomy-full-module --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept autonomy-full-module` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue autonomy-full-module` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/autonomy-full-module`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
