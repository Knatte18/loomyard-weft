---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The two rows were added and the two older rows kept, but the report does not say the Go runs are among the smallest on record, since no search of every run by changed lines was made. It says the records hold Go runs of the size of the largest cs run."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

All six are in one commit, `72f1102f0`, in `docs/research/csharp-run-trial.md`.
`lym gate test --guards` passed on it, and `lym loom lint-comments --base 357105926` found nothing.

- F1: added column A to the cost table, read from the run's archive tag (the session records sum to 1.93), and removed the sentence saying the records were lost.
- F2 (fixed differently): added the 30-line and 68-line Go runs, with the resumed run's active time beside its whole time.
  Timing, profile and line counts were read from `lym report timing`, the archive tags and the landed commits.
- F3: fault 2 now names `vstestCounter.Unparsed` and the farm-only fallback in `tierFailedRun`.
- F4: run D's `code-burler-fix` row now says computed scope, ran no test.
- F5: replaced the landing time with the landing gate's start and the three Finalize end times, read from the runs' status files.
- F6: narrowed the heading of fault 1.

No test was added or changed.

The change description, `_lym/landing/summary.md`, was edited for the self-check finding below, and `lym loom validate-description` passed on it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, the change description still said run A's cost could not be read and that every Go run on record was larger: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
