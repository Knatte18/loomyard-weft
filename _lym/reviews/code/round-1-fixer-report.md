---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- F1 (commit `ce4cbbdd6`): in `contracts/stencils/burler/burler-step-fix.md`, a `fix` key proposing validator-refused text is now never fixed as proposed.
  The finding gets its disposition in the existing order, and a fix of it is marked fixed differently, in a form the validator accepts.
  The review's replacement sentence is split into shorter sentences to keep each line within the line limit, with the same meaning.
- F1: in `_lym/landing/summary.md`, changed the second sentence of the `burler-step-fix.md` bullet as proposed.
  `lym loom validate-description` then answered `ok: true`.
- `lym gate test ./contracts/stencils` passed at tier0, with no failures.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
