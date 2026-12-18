---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both findings touch `PATTERN.md`, so they form one group and one commit, `87d6029a8`.

- **F1.**
  The commit body ends with the `Pattern-Departure: PATTERN-loom-core` trailer, word for word as the review gives it.
  `_lym/landing/summary.md` states the departure in the **PATTERN.** bullet: the overview line drops 'on shared hub templates' and says 'a core rule' for 'a core row's rule', because the declared text passes the 15,564-byte headroom line.
- **F2.**
  `PATTERN.md:52` and `pattern/PATTERN-hub-events.md:3` read "from each verb's choke point and dobby;" again.
  `PATTERN.md:45` and `pattern/PATTERN-loom-core.md:3` read "tested by broad flows via exported verbs".
  `PATTERN.md` measures 15,564 bytes (`wc -c`), at the headroom line.
  The summary now names three kept rewrites, `PATTERN-tent-git-writes`, `PATTERN-shuttle-provider-seam` and `PATTERN-strand-broker`, as the room made for the `PATTERN-loom-core` line, and the clause about `PATTERN-hub-events` is gone.
- `lym loom validate-description` answered `ok: true`.
- `lym loom lint-comments` answered `ok: true`.
- `lym gate test --guards` passed: tier0 7788 passed, 0 failed; the tier0 and tier1 guard runs passed, 0 failed.
- No test was added or changed, so no red-check applies.

## Self-check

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
