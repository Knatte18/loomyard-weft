---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `90f85ba54`): in `internal/shuttleengine/claudeengine/machineusage.go`, the `knownHubAccountDirs` doc gained the line `Inside an area it returns only the told worktree's own.`
  The file header now ends `and every hub's per-hub block still counts beside the machine-wide one, inside an area only the own hub's.`
  Both are comment-only edits as the review proposed, so no test was added or changed and no red-check applies.
  `lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
