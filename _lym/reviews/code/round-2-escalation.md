---
round: 2
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `gate-report-drift-config-fixes` has stopped at round 2 and is `awaiting` a decision.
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

- `F5` (MEDIUM): Issue #380 asks to profile `lym report landed` and cut its time per call. Commit c32adf69 opens with the verb taking minutes per call, and its Root-Cause trailer names the blame of every landing as the defect. Neither it nor the change description carries a before or after figure, and no profile shows that the blame was the cost. The decision record holds no added entry that rules on this. Fix: This needs a figure only a build of another commit gives, so the run's parent decides between two choices. Either take the wall time of `lym report landed` on this hub with a binary built at 65dc89da113aeea791f2d5cb84b522a1b250ff46 and with one built at HEAD, and put both figures in the #380 section of _lym/landing/summary.md. Or accept the fix without figures, and the #380 section states that the time per call was not measured.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Issue #378's ask is still only half met. writeRunSettings no longer removes a local file it never wrote, but it still replaces the whole <module>.local.yaml of every module the prepared run settings name through WriteLocalOverride (internal/battencli/wire.go, fsx.AtomicWriteBytes), whether or not an earlier Call wrote that file. Every profile in internal/runprofile/template.yaml names loom for every recipe, so a `lym config loom --layer local` override set while the run starts is always lost. A beam or drift override, the modules in the reported case, is lost whenever the task's run_settings name that module. The change description's claim that "an override set at any time during creation holds" is not borne out, and internal/battenshed/doc.go and deps.go still say such a hand edit is lost. Fix: Make the issue's ask hold for a named module too. Either (a) in seamchild.go writeRunSettings, for each module in modules whose local file exists and is not in earlier (a file this producer never wrote), keep that file's keys: lay its keys over the prepared document key by key, write the result, and leave the module out of the record written by recordWrittenOverrides, so a later Call never removes it. This needs a new SeedChildDeps seam in internal/battenshed/deps.go that reads one module's local file, wired in internal/battencli/wire.go beside WriteLocalOverride. Unverified: which yamlengine helper lays one YAML document's keys over another's; read internal/yamlengine before choosing one. Or (b) make `lym config <module> --layer local --set` refuse in a task worktree whose run has not passed Seed-Child, with a refusal that names the row and says to retry once it is Done. With either, update the Seed-Child paragraph in internal/battenshed/doc.go and the RemoveLocalOverrides comment in deps.go to state what a named module's existing file keeps, and add a row to TestSeedChild_RunSettings where an operator's file of a named module exists before the first Call and its key survives. Then correct the #378 section of _lym/landing/summary.md to what the code does.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add gate-report-drift-config-fixes --by parent`.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling accept gate-report-drift-config-fixes` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add gate-report-drift-config-fixes --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept gate-report-drift-config-fixes` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/gate-report-drift-config-fixes`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
