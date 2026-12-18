---
dispositions:
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer-report, round 1

F1 and F2 are `decision`-class findings held by the parent, so this report leaves them out.

## Changes

- F3: `docs/research/reed/typing-lag/typinglag_linux_test.go:128` — the `childStarts` comment no longer names status jobs.
  Committed as `354de1c9b`.
  The guards gate passed and the comment lint was clean.
- F4: `_lym/landing/summary.md` — the blast radius line now reads `**Blast radius:** landing`.
  `lym loom validate-description` accepts it.
  The file is a run record under `_lym`, so it is not committed.

No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency: returned no findings.
- fix-proposal: returned no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
