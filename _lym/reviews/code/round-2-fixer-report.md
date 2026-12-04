---
dispositions:
  - id: F8
    disposition: fixed
---

# Fixer report, code review round 2

## Changes

- F8, commit `7e2306043`:
  - `needsGitHubOnDisk` and its doc comment moved unchanged from `internal/landingshed/finalize.go` to `internal/landingshed/finalize_pr.go`.
  - The `pullrequest` import left `finalize.go`.
  - The `finalize_pr.go` file header gained a sentence naming the lock-free reading of whether a landing needs GitHub.
  - The `finalize.go` entry in `fileLengthRatchet` dropped to 1722, the file's line count.
  - The dirty-parent design bullet in `_lym/landing/summary.md` now gives 1722 and names the moved function; `lym loom validate-description` passes.
- Verification: `lym gate test ./cmd/lym ./internal/landingshed` passed in tier0 with 0 failures.
  A header comment was reworded after that run to satisfy `lym loom lint-comments`, which then passed.
- Red check: with one comment line added to `finalize.go`, `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` ran in tier0 and failed with "1723 lines, past its ratchet entry of 1722".
  The line was removed again, and `git status` and `git diff` were empty.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
