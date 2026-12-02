---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

All six findings are fixed as proposed. Only `.md` files changed, so no test was added or changed and no red-check applies.

- F1, F2, F3 and F5 share files and form one commit, `d2cccb6be`.
  - F1: dropped "or lets a refused step through" from the definition of critical in `pattern/PATTERN-test-speed.md`, `loom-rubric-code-review.md`, `loom-rubric-plan-review.md`, `loom-rubric-discussion-review.md` and `burler-fix-check-rubric.md`.
    A search of the repository's `.md`, `.yaml` and `.go` files finds no copy left.
  - F2: the critical-case missing-test finding is now never BLOCKING in the code-review rubric (MEDIUM at most), the plan-review rubric (both bullets) and the discussion-review rubric.
  - F3: in the plan-review Reachability bullet, the upstream-rejected-input rule moved ahead of the no-test sentence and has its own subject.
  - F5: `PATTERN-test-speed.md` now reads "A redundant test is a finding, as a missing test for a case that broke before or guards something critical is."
- F4: `harden-rubric-review.md` now says a finding may ask to merge narrow tests or drop a narrow test a broad one already catches, commit `70cc7a0e2`.
- F6: `loom-block-plan-cards.md` now says a raw I/O error "needs no named input and no test", commit `3ff2ed7a9`.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: reported, no findings.
- fix-proposal: reported, no findings.
- fix-affected-set: reported, no findings. F3 to F6 were left unchecked, since each is a single site.

## Disputed

None.

## Deferred

None.

## Rulings

None.
