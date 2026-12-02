---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `recipe-config-by-recipe` has stopped at round 1 and is `awaiting` a decision.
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

- `F7` (MEDIUM): Ordering against config-version-skew (T7) is a parent call. While this task lands first, an older running build fails its profiles load and every run seed once the walk moves profiles.yaml and run_settings, since checkProfiles is the profiles module's CheckLoad (internal/configreg/configreg.go:174) and PrepareRunSettings refuses an unregistered module (internal/configreg/runsettings.go:55-57). Fix: For the run's parent: choose one. (a) Land config-version-skew first, so a build that tolerates unknown modules in settings blocks is deployed before this task's walk moves them. (b) Land this task first and accept that every older build still running fails its profiles load and run seeds until it is replaced, as the Constraints bullet states. (c) Widen this task to keep old-named blocks readable by older builds, which the support log's Rejected alternatives turned down. Record the call as a decision on this run.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The cross-module pass has no target file on several of the reconciles D2 names, so D3's stub rewrite can lose the hub's tuned tapestry values; the Constraint's claim that SeedDefaults seeds jacquard.yaml and motif.yaml before the pass contradicts D2's order Fix: In D2, state that the cross-module pass creates an absent target file at the old file's layer when it has a value to move: the sparse hub base (header plus the moved units) in the board dir, the worktree file, or the local file. State that this holds on every site D2 lists, including clone (internal/fabriccli/clone.go:73) and lym fabric reconcile (internal/fabriccli/fabric.go:705), which call ReconcileHubWideAt without SeedDefaults. In D3, state that the hub tapestry.yaml becomes the stub only after its values are written to jacquard.yaml. Rewrite the Constraints bullet 'The new modules' hub base files' to match: the seed runs inside each module's own turn of ReconcileHubWideAt (internal/configsync/configsync.go:515-530), after the pass, so it finds the file the pass created; drop the claim that the seed comes first. Add a clone or lym fabric reconcile case on an unwalked hub holding a tuned tapestry.yaml to the acceptance criteria, as a row of the walk test or the configsync test, asserting the value loads from jacquard.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add recipe-config-by-recipe`.
The verbs that record the segment's outcome:

- `lym loom circling continue recipe-config-by-recipe` for a round over the amended record
- `lym loom circling accept recipe-config-by-recipe` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add recipe-config-by-recipe --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept recipe-config-by-recipe` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue recipe-config-by-recipe` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/recipe-config-by-recipe`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
