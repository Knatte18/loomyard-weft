---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `run-scripts-in-repo-language` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F6` (MEDIUM): a hub on the none scoper, whose language lym does not know, is refused every interpreter, and every hub is refused perl, ruby and php, though the board entry refuses only a language the repository does not use as read from what lym knows; the steer then claims none of them runs the language this repository is written in, which lym cannot know for such a hub Fix: Choose one: (a) accept it: a none-scoper hub and an unrowed language are refused every listed interpreter, and reword the steer's opening in `foreignScriptWayForward` so it claims only that none of them is the hub's language row; or (b) add no foreign-script row when the hub's row lists no source extension (the none row), so a hub whose language lym does not know keeps its interpreters, and add a `TestRows_PatternsDenyAndAllow` row for it.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): perl, ruby and php are hard-coded as a language list in shellguard, outside langtable, which PATTERN-code-conventions (No hard-coded choice) forbids; a later ruby row could not lift ruby for its own hub without a shellguard edit Fix: Move the list into the language table's one file: add a top-level key beside `languages` in internal/langtable/languages.yaml (for example `unrowed_script_interpreters: [perl, ruby, php]`), add it to `tableFile` in internal/langtable/langtable.go, check each entry against `interpreterPattern` in Parse, keep it on `Table` and expose it through a method such as `UnrowedScriptInterpreters() []string`. In internal/shellguard/foreignscript.go delete `unrowedScriptInterpreters` and have `foreignScriptInterpreters` append `languages.UnrowedScriptInterpreters()` minus any name the hub's own row lists in `Files.ScriptInterpreters`, so a row that later claims one lifts it for its own hub. Update docs/languages.md, whose new bullet says perl, ruby and php are refused in every hub, to name the new key.
- `F2` (BLOCKING): Rows reads the package-level langtable.Shipped() instead of being handed the shipped table, against PATTERN-language-table: a site that reads every row in every hub, such as the shell guard, is handed the shipped table at its call Fix: Give `shellguard.Rows` a `languages langtable.Table` parameter beside `language` and pass it to `foreignScriptRow` in place of `langtable.Shipped()` at rows.go:656. Each production caller passes `langtable.Shipped()`: claudeengine settings.go `shellGuardDenies` and manifest.go `guardCandidates` (thread it through `standingDeniesFor` the way `language` is threaded), and codexengine guards.go `installedGuards` and manifest.go `guardCandidates` (carry it in `guardInputs` and `launchFacts` beside `language`). Tests and init calls pass `langtable.Shipped()` or a table they parsed. The init check at rows.go:955 may keep reading `langtable.Shipped()`, since it checks the shipped rows at load.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add run-scripts-in-repo-language --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule run-scripts-in-repo-language --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue run-scripts-in-repo-language --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept run-scripts-in-repo-language` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept run-scripts-in-repo-language` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue run-scripts-in-repo-language` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/run-scripts-in-repo-language`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
