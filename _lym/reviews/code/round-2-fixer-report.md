---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1, committed as `1a1d0e0cb`, carries out ruling arbiter-r1-303c9b.

- `internal/shuttleengine/claudeengine/settings.go`: removed the `IncludeGitInstructions` field and its comment, and restored the doc comment of `settingsDoc`.
- `internal/shuttleengine/claudeengine/doc.go`: removed the `includeGitInstructions` paragraph.
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`: regenerated with `-update`.
  The three claude engine files have no diff against the merge base `ef04c72ea`.
- `docs/research/tokens/setup-context-2026-12-09/report.md` and `docs/research/README.md`: the outcome reads ranks 2, 4, 6 to 8, 10 and 12, with ranks 3 and 9 waiting on a launch check.
- `_lym/landing/summary.md` (not part of the commit): the same ranks, the rank 9 bullet removed, its design decision rewritten and the Tests clause removed.
  `lym loom validate-description` passes.

`lym gate test ./internal/shuttleengine/claudeengine` passes: 1202 passed, 0 failed, 12 skipped.
`lym loom lint-comments` passes.
No test was added or had an assertion changed, so no red check applies.

## Self-check

No fork returned a finding: fix-code-correctness, fix-code-consistency and fix-proposal each reported no findings.

## Disputed

## Deferred

## Rulings
