---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed line said a missing file names an item already settled or past its retention. The proposal fork showed the file also goes when creel moves the question to the orch (relay.go:267-273), where the orch still has to act on the question's own mail. The line now lists every removal and says only the forward itself needs no action.
  - id: F2
    disposition: fixed
---

## Changes

- F1, `contracts/orchrole/orch-role.md`: added a line under `## The autonomy module's mail` saying a missing forward file was removed after its question was answered, settled or moved to the orch, or after its retention, and the forward itself needs no action.
  Committed twice: the proposed wording first, then the widened wording after the self-check.
- F2, `_lym/landing/summary.md`: the retention bullet now says "A file a live relay entry records by path stays past the bound".
  `lym loom validate-description` answered ok.
  The file lies under `_lym`, so it has no commit of mine.
- `lym loom lint-comments` answered ok before each commit.
- No test added or changed, so no red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, F1's line leaves out a question moved to the orch; fixed differently by widening the line (see F1).

## Disputed

None.

## Deferred

None.

## Rulings

None.
