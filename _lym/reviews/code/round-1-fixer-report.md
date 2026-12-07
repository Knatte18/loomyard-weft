---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: added an empty commit, `farmlisten: fix F1 — record the root cause of the node-dist npm and npx failure`, with the `Root-Cause:` trailer the finding gives. No code changed.
- F2: in `_lym/landing/summary.md` under `## Design decisions`, replaced `so no kind can send the same path twice.` with `so a kind's kept tree never sends a written program's path a second time.` `lym loom validate-description` passed.

No test was added or changed, so no red check applied, and no code changed, so no test gate ran.

## Self-check

No fork returned a finding: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set.

## Disputed

## Deferred

## Rulings
