---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

- F1, `contracts/stencils/landing/landing-fragment-earlier-facts.md`: replaced the last line with the review's wording,
  so a count of how often something occurred may come from the two sources and every other figure may not.
  Commit `5c6ec9c0a`.
- The same sentence is broken in two, under the line limit, after the self-check.
  Commit `abf00844f`.

No test was added or changed.
`lym gate test --guards` passed before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, the new sentence stood on one line past the 120-character limit; fixed as proposed in `abf00844f`.

## Disputed

## Deferred

## Handed to the parent

## Rulings
