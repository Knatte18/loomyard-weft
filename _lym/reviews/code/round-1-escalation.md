---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `gate-scope-per-language` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F5` (MEDIUM): At a landing key, a diff_only tier and every tier of a low-risk change now skip other hub languages' source, and tiers of other languages narrow there for the first time, while the goal says landing still runs every tier whole. Fix: The operator or the run's parent chooses. Either accept that the opt-in keys gate.tiers.<tier>.diff_only and gate.risk.low_paths narrow each language's tiers at landing by the five rules, as docs/languages.md now says with "bar a tier it narrows", and record that decision. Or keep landing as it was: narrowOwnDiffOnlyTiers treats a file for which cfg.OtherLanguageFile holds as one that runs its tiers whole, and narrows only the tiers of the language gate.scoper names, with docs/languages.md and the function's comment changed to match.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Under --card, a tier of a row with no source extension, such as none, runs nothing when the cards name only symbols of another hub language. Fix: In cardSeeds, drop a seed with a Language only when the call config's own row lists source extensions, so return seeds unfiltered when len(row.Files.SourceExtensions) == 0. deriveWholeScope then sees a seed with an empty File and runs the tier whole, as rule 4 of docs/languages.md says for such a row. Say so in the comment of cardSeeds. Add the case to the tests over every row in internal/gatecli/scopekind_test.go: with InertPaths set, call scopeKindOf(view).derive with form scopeCard, a Go plan and one card targeting internal/x#Run, for the view of each row that lists no source extension beside a go tier, and want its tiers whole. Unverified: that the test can build scopeCall with a plan in code and no location; deriveWholeScope reads neither location nor green in the card form.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add gate-scope-per-language --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule gate-scope-per-language --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue gate-scope-per-language --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept gate-scope-per-language` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept gate-scope-per-language` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue gate-scope-per-language` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
