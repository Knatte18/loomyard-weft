---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- **F1:** `PiecerRun` in `internal/dobbyengine/piecer.go` takes the latest entry of the strand name and finds nothing when that entry has an owed line.
  Its doc comment and `_lym/landing/summary.md` say so.
  `TestPauseAndResume_ApplyTheCallerRules` gains an older `memberSlug` entry under the same name.
  Red-checked: with the old one-match rule restored in the working tree, the tier 1 run of that test failed at `cli_test.go:526` (piecer hold of its run refused).
  The review's unverified fact, that the test fails on the old code, holds.
- **F2:** `docs/overview.md` states the piecer's reach in the tender entry.
- **F3:** `refuseCaller` returns a piecer's refusal without asking the sandbox check, and passes `piecerRun` straight through.
  Its comments, `internal/tendercli/doc.go`, the sandbox sentence in the tender entry of `docs/overview.md` and the summary say a piecer gets no sandbox reach.
  No test added, as the review asked.
- **F4:** `internal/tendercli/doc.go` names the escalate verdict as a piecer's way forward.
- **F5:** the `**Door:**` line of `_lym/landing/summary.md` reads one-way.

`lym loom validate-description` and `lym loom lint-comments` pass.
The gate passed with `--guards` over `internal/tendercli`, `internal/dobbyengine` and `internal/sandboxhub`, and at tier 1 over the first two.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (`internal/sandboxhub` package doc and the `sandboxhub` line of `docs/overview.md` omit the piecer exception): fixed, in a commit of its own.

## Disputed

None.

## Deferred

None.

## Rulings

None.
