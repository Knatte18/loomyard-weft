---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `hub-languages-around-gate` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F5` (MEDIUM): One tier whose scoper is `none` now lifts the whole foreign-script guard: a go hub with such a tier refused perl, ruby, php and node to its run sessions before this diff, and refuses none of them now. Fix: The run's parent chooses between two behaviours, since the entry asks only that a run may start the interpreters of each hub language. (a) Accept it: a `none` row stands for a language the table does not know, as docs/languages.md now says, so its interpreters cannot be told apart from foreign ones; the code stays as it is. (b) Keep the guard as before for a hub whose gate.scoper row lists source extensions: a tier's row without source extensions then adds no interpreter and lifts nothing, and only a hub whose own row lists none has no guard. For (b), change knowsEveryLanguage to judge hub[0], the row of gate.scoper, and change its doc comment, the Rows doc in internal/shellguard/rows.go, internal/shellguard/doc.go, docs/languages.md, docs/overview.md, the hub {sampleLanguage, noneLanguage} in internal/shellguard/rows_integration_test.go and the comments on the hub's languages in internal/shuttleengine/config.go and both engines with it. Under (b) the result depends on which row gate.scoper names, which the operator decision argues against. Either way, a tier scoper that names no row, in a gate config that does not load, gives the zero row and lifts the guard too; settle that case with the same choice.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A go plan that creates a new Go file by path and edits a file of another language is refused with a blocking plan-language-mismatch, so a valid two-language plan does not pass under the language `go`. Fix: In the target loop of languageMismatchFindings, before the `continue` of the `IsHandleRef(target) || createTargets[target]` branch, set evidence.ownSeen to true when the target is a file path (the `file, isPath` pair PathEntryPath already returned) whose extension's row, by plan.Languages().RowOfSourceExtension(path.Ext(file)), is the plan's own row. Do not call evidence.note there for a created file of another row, since that would report a plan the pure half already refuses a second time. Say in the function's doc comment that a created file of the plan's own row is evidence of its language. Extend the table of TestGlyphChain_CSharp in internal/planglyph/glyphchain_test.go with one row, language go, that creates a Go file by path on one card and edits csharp/Renderer.cs on the next, and expects no finding.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add hub-languages-around-gate --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule hub-languages-around-gate --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue hub-languages-around-gate --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept hub-languages-around-gate` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept hub-languages-around-gate` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue hub-languages-around-gate` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
