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

- F1, F2, F3 (`docs/research/platform/landlock-cost-2026-12.md`, commit 63d2ff732; F1 refined in 636fec0d6):
  finding 3 now states the new-binary first-run figures and the git steps' figures from the table;
  finding 1 gives the per-operation rises and the 3000-stat product (1.2 ms);
  line 17 names the 3 ms as OSL-1046's `machinecost probe` figure and `gate-test-xdr.md` as its gate test timings.
  No file in the repository was found that holds the probe figure, so it carries no source link.
- F2, F5 (`_lym/landing/summary.md`, not committed since it lies under `_lym`):
  first Findings bullet carries the same rises; the marketplace-check sentence now says the check stays in `writeInitialAreaFile`.
  `lym loom validate-description` passes.
- F4 (`tools/machinecost/main.go`, commit 52df903b7): the package doc names the lym temp root inside the area root and says both roots stay.
  `go vet ./tools/machinecost` and `lym loom lint-comments` pass.
- No test added or changed, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM: summary Design decisions still credits `gate-test-xdr.md` with OSL-1046's figures (also raised by fix-proposal, LOW) — fixed.
- fix-consistency, LOW: summary's Findings on Neve omits the new-binary separation (also raised by fix-proposal, LOW) — fixed with a new bullet.
- fix-consistency, LOW: finding 2 and finding 3 not reconciled on the new-binary row — fixed with a sentence saying three runs cannot attribute it.
- fix-proposal, LOW: finding 3 heading read as a no-cost verdict — fixed, heading retitled.
- fix-code-correctness: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
