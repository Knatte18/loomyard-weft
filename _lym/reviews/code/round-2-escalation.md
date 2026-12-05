---
round: 2
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `area-enabled-switch` has stopped at round 2 and is `awaiting` a decision.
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

- `F2` (MEDIUM): The board entry asks that lym beam start, with area.enabled on, boot the hub inside its area through the supervisor; from a host shell the diff keeps refusing beam start over an area hub and names lym area start, as the change description's own design decision rather than a parent correction Fix: Defer to the run's parent, who rules on one of two choices. (a) Accept the refusal naming `lym area start` and `lym reed attach` as meeting the entry. (b) Build it: `lym beam start` from a host shell over a hub whose switch is on starts the area as `lym area start` does, then boots through the supervisor. The fixer leaves the code as it is until the parent rules.
- `F3` (MEDIUM): A hub that already runs with an area file keeps its area only until it stops; with the switch off by default its next start runs with no area, and no refusal, warning or migration tells the operator the confinement is gone Fix: Defer to the run's parent, who rules on one of two choices. (a) Accept it, under the entry's `off by default now`. (b) Make it visible: when `areaBoot` (internal/hubgeom/areaboot.go) finds an area file with the switch off, it logs a warning through `internal/logger` naming the area file and `lym config area --set enabled=true`. The fixer leaves the code as it is until the parent rules.
- `F4` (LOW): On a stopped area hub with the switch on, the guard refuses lym config area from a host shell, so turning the area off takes lym area start, a write from a pane and lym area stop, or removing the area file by hand; that works against the entry's ease of choosing Fix: Defer to the run's parent, who rules on one of two choices. (a) Accept the cost the change description records. (b) Exempt `lym config area` from the guard over an area hub from a host shell, in `IsExemptCommand` (internal/areacli/guard.go). The fixer leaves the code as it is until the parent rules.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): PATTERN-config-layers' Local files bullet still says no hub layer holds an area setting, while the diff adds the hub-wide area module whose area.enabled internal/areaengine reads from the hub's board config Fix: In pattern/PATTERN-config-layers.md, rewrite the bullet at lines 66-67 to admit the switch. Keep its first sentence and its claim that only `internal/areaengine` reads the area file from outside the area, and replace `and no hub layer holds an area setting.` with text such as: `The one area setting a hub layer holds is the hub-wide area module's switch, area.enabled, which internal/areaengine reads with no symbolic link followed; the area is on only while the area file exists and the switch is on.` Keep the bullet's semantic line breaks: one sentence per line, under 120 characters each. The parent ruled this finding in scope, so no Pattern-Departure trailer is needed.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add area-enabled-switch --by parent`.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling accept area-enabled-switch` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add area-enabled-switch --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept area-enabled-switch` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/area-enabled-switch`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
