---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `language-as-config` has stopped at round 1 and is `awaiting` a decision.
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

- `F10` (MEDIUM): D9 treats pytest-counter as a drafted task that stands, but the board shows it running in Weave, changing internal/gateslot, internal/gatecli including farmBar, internal/farmwire and internal/farmserve, the same packages this task re-seats; the record names no such peer conflict Fix: For the parent: decide the order of the two runs, either this task waits for `pytest-counter` to land and builds on its gatecli, farmwire and farmserve changes, or `pytest-counter` lands after and moves its farm and counter code onto the table. The writer then names the chosen order under Open risks and corrects D9's pytest-counter line from a draft to a running task.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): No Decision defines the narrowing source that the D5 criterion requires; deriving it from D2's Files group makes .cs-only and .py-only changes trusted by Finalize's narrowed gate, where today only go is trusted Fix: In D2's Gate group add the field: its narrowing source, the one source extension and fixture directory over which a gate narrowed to its scope is trusted to judge a change, absent for a row whose narrowed gate is never trusted. State in D5 that only the go row sets it (`.go`, `testdata`), so `gateslot.Config.NarrowingTrusted`'s result stays false for none, dotnet and python. Keep the D5 acceptance bullet's `narrowing source` value, now defined by this field.
- `F2` (BLOCKING): One union of build-config names and extensions cannot reproduce both union sites, since the shell guard refuses any .mod or .sum by extension and lacks .work while fixcap names go.mod, go.sum and go.work by base name; either derivation widens or narrows a guard against D1's bound and D5's no-change claim Fix: In D2's Files group split the build-config facts into two lists with their readers named: the shell guard's refused extensions (go row: `go`, `mod`, `sum`; dotnet row: `cs`, `csproj`, `sln`, `props`, `targets`; python row: `py`) and the fixer cap's build-config base names and extensions (go row: `go.mod`, `go.sum`, `go.work`; dotnet row: `.csproj`, `.sln`, `.props`, `.targets`). In D5's union bullet name which list each site reads. State that `.fsproj` and `.vbproj` stay in the dotnet scope kind's code and join neither list, so `internal/shellguard/rows.go`'s `sourceFilePattern` and `internal/landingshed/fixcap.go`'s refusals keep today's sets.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add language-as-config`.
The verbs that record the segment's outcome:

- `lym loom circling continue language-as-config` for a round over the amended record
- `lym loom circling accept language-as-config` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/language-as-config/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/language-as-config/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/language-as-config/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/language-as-config/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/language-as-config`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add language-as-config --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/language-as-config`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept language-as-config` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue language-as-config` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/language-as-config`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
