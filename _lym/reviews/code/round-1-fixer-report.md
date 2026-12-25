---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

Commit `e5402d8f9`, `docs: fix F1 — record next step 5 of the gate-times study as acted on`.

- F1: the `outcome` in the preamble of `docs/research/farm-new-cpu-gate-times.md` and the `Outcome:` line of its entry in `docs/research/README.md` now say that next step 5 is acted on and the other next steps are not.
  `status` stays `open` and the body of the report is unchanged.

No test was added or changed, so nothing was red-checked.
`lym gate test --guards` passed, and `lym gate test ./cmd/lym -- -run TestResearchPreamble -v` gave 20 passed, 0 failed.
`lym loom lint-comments` reported no finding.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
