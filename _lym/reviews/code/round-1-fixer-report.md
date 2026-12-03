---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: added the `- Bound:` line under `## Enforcement` in `pattern/PATTERN-file-length.md` as proposed (`dc355afd3`).
  Fixed as proposed, then broke the line after `passes;` in a follow-up commit, so it stays under the line limit.
- No test added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the added line passed the line limit; fixed by breaking it at the semicolon.
- fix-proposal: LOW, the same line-length point (merged with the one above); fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
