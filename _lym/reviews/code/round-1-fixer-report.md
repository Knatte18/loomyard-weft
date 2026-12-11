---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `docs/research/run-time-savings-study.md:11-12` now says that of the week's 67 round-1 continues of every kind, 64 answered a decision-class escalation and 3 were budget continues over open BLOCKING entries.
  The split comes from `_lym/landing/summary.md`; the rank 3 body is unchanged.
- F1: the index entry at `docs/research/README.md:524` carries the same split, recast as a clause of its own after the self-check forks found the first wording ungrammatical in that entry's list of reasons.
- Commits: `42d9cd8ef` (study and first index wording) and `0153d7515` (index grammar).
  The second commit reaches a file the first changed, so it is separate by the group rule.
- No test added or changed, so no red-check applies. `lym loom lint-comments` reported ok before each commit.

## Self-check

- fix-code-correctness: LOW, README sentence ungrammatical after the edit; fixed as proposed in `0153d7515`.
- fix-code-consistency: no findings; it noted the same awkward wording, which `0153d7515` fixes.
- fix-proposal: LOW, the proposed wording pasted into the index entry broke its list of "since" reasons; fixed in `0153d7515`, merged with the correctness lens's finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
