## Goal

````markdown
Imported from [issue #374](https://github.com/Knatte18/loomyard/issues/374).

The Drift-Verify judge guard halted a run as `blocked` (anomaly `escalation-to-human`) four times at one row.
Each halt blamed the judge session for adding `_lym/kept/asks/ask-1.report.yaml` and `_lym/kept/asks/asks.json`.
Both are lym's own ask records, not task files.

Quoted from the halt notes:

```
decision halt: the judge session changed what it may not: records: src/csharp/NORCE.Models/_lym/kept/asks/ask-1.report.yaml was added (modified at 2026-12-03T07:36:54Z, inside the judge session's window from 2026-12-03T07:36:27Z to 2026-12-03T07:37:01Z, so by the judge session or a process working beside it)
```

Later halts at the same row, after resumes:

- The resume re-check reported the same two paths as "changed", and "restored since the last check" as "added".
- A third halt reported the window as 07:36:27Z to 08:08:40Z, with `ask-1.report.yaml` modified at 07:38:34Z and `asks.json` at 08:08:34Z.
- A fourth reported the window as 07:36:27Z to 08:10:52Z, with both files modified at 08:10:46Z.

Why this is abnormal:

- The attribution rule is "modified inside the judge session's window, so by the judge session or a process working beside it".
  The window stayed open across several resumes and grew from about 34 seconds to about 34 minutes.
  Any write by another lym process in that span, here the ask-record writer, is therefore blamed on the judge.
- The later modification times (07:38:34Z, 08:08:34Z, 08:10:46Z) fall after the first halt, while the run sat blocked.
  A judge session that had already ended could not have written them.
- The way forward asks the operator to delete the added paths.
  Those paths are lym's own `_lym/kept/asks` records, so deleting them discards ask state, and the next resume can trip again.
  The run only passed Drift-Verify on a later goto.

What to do:

- Exclude lym's own `_lym/kept/asks` records from the judge guard's "records" check, or attribute a write to the judge only when it can be tied to the judge's own process.
- Close the judge window when the judge session ends, so a resume does not reopen it.

Provenance: task `rate-step-rise-time-gap`; notes `loom-halt.md`, `loom-halt-2.md`, `loom-halt-3.md`, `loom-halt-4.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - judge-ends-unreturned-window-open (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
