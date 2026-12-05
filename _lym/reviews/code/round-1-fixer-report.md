---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed Harden-Burler-Fix text said its call passes `--no-carry`; the code shows only the hardener's live run does (`internal/loomcli/hardenwiring.go:248`), while the `harden-burler-fix` verify call is `lym gate test --wait --gate harden-burler-fix ./tools/...` (`internal/loomcli/wiring_harden_integration_test.go:87`). The bullet now says the verify call reuses a pass and only the live run never does.
  - id: F2
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1: `_lym/landing/summary.md` gained two bullets in the gate-site section: Webster's end gate and Webster-Burler-Fix's round gate, and Harden-Burler-Fix.
  The Harden-Burler-Fix bullet differs from the proposal, as the front matter says.
  `lym loom validate-description` passes.
  The `_lym` record is not committed, as its owner commits it.
- F2: `internal/gatecli/scopekind.go` comment above `green` replaced as proposed.
  Committed as `fa9219def`.
  `lym loom lint-comments` passed, and `lym gate test ./internal/gatecli` passed with 0 failed.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM: the Harden-Burler-Fix bullet wrongly said its verify call passes `--no-carry`. Fixed, as F1 above.
- fix-consistency, LOW: same root cause as the MEDIUM finding. Merged and fixed with it.
- fix-proposal: no findings.
- fix-affected-set, LOW: the site list omits the red-first gate, `lym webster verify`, Drift-Verify and PR-Review. Not made: the review asked for the Webster and Harden sites, `final` already covers the Webster verify call, and the others are an unrequested addition that the fix did not worsen, so the rubric excludes it. I did not read where the red-first call stands on `--no-carry`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
