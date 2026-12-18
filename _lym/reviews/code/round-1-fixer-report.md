---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1 (commit `b506813e8`): `internal/loomcli/validate.go` declares the constant `validateDescriptionVerb` with a doc comment.
  The constant is used for the `Use:` field of `validateDescriptionCmd`, in `verbReadsOnlyRunRecords` (`internal/loomcli/arm.go`),
  in the `case` of `verbUsesLightweightWiring` (`internal/loomcli/cli.go`),
  and in the `arm` call and `t.Fatalf` text of `wiringArmWorktreeFileVerbs` (`internal/loomcli/wiringfamily_pairhub_test.go`).
- The review's fix named "both arm calls" in the wiring test; that file holds one `arm` call for the verb, which uses the constant.
- Verified: `lym gate test --guards ./internal/loomcli` passed (tier0 tests, vet and guards, tier1 guards), and `lym loom lint-comments --base 670fd1b75` was clean.
- No test was added or changed in its assertions, so no red-check applies.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
