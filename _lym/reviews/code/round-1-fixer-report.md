---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, commit `45786a6a6`: `vettingOutdated` in `internal/boardengine/intake.go` now says "at least the newest %d came after the vetting".
  The row in `internal/boardcli/intake_test.go` asserts the old text by substring and still matches, so no test changed and none needed a red-check.
- F2, commit `4c9d8e11c`: `plugins/ly/skills/board/SKILL.md` states that the number is every comment GitHub shows on the issue, pointer comments included, which `list --full` leaves out.
  The `intake import` help is unchanged, as the review asks.
- F3, commit `8e809523b`: `internal/boardcli/doc.go` states that `intake import` prints the slug of the entry it wrote, which for a fold is the entry folded into.

The gate ran with `--guards` on `./internal/boardengine` and `./internal/boardcli` before the commits: tier0 1346 passed, 0 failed, 17 skipped; guards 450 passed in tier0 and 33 in tier1; vet passed.
`lym loom lint-comments` against the merge base with `main` reported ok.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-code-consistency: reported, no findings.
- fix-proposal: reported, no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
