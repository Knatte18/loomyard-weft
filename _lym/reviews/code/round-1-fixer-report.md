---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed single line passes the review's wording but exceeds the 120-character comment limit that `lym loom lint-comments` enforces, so the same sentence is split after \"alike,\" over two lines."
---

# Round 1 fixer-report

## Changes

- F1, `_lym/landing/summary.md` `## Build time`: the section now gives the full argv of both rows, the dynamic row as the plain dev-stamped `go build` and the static row as the argv `buildCommand` gives on Linux.
  The rows were re-measured with those argvs, three warm runs each, and one cold run each with `GOCACHE` pointed at a fresh empty directory under `.scratch/`.
  Dynamic: cold 32.46 s, warm 2.98, 2.99, 3.09 s.
  Static: cold 35.24 s, warm 3.24, 3.06, 3.09 s.
  The conclusion is rewritten from these figures: no slower on a warm cache, about 3 s slower cold, paid once per machine.
  I did not time `go run ./tools/deploy -dev`, since the review offered the full argv as the alternative.
  The cold directories were removed by their literal paths.
  `lym loom validate-description` reports ok.
  This file sits under `_lym/landing` and is not committed by this round.
- F2, `tools/deploy/main_test.go:241-242`: the doc line now reads "A production and a dev deploy build lym alike, so a dev lym serving the gate farm needs no C library on the farm machine.", split over two lines.
  Committed as `6cbc3d773`.
  `lym gate test --guards ./tools/deploy` passed (tier0 21 of 21, tier0 guards 307 of 307, tier1 guards 5 of 5), `go vet ./tools/deploy` passed and `lym loom lint-comments` passed.
  No test was added or changed, so there is nothing to red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
