---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `docs/overview.md`, `internal/dobbyengine/` row: "at full" now reads "with auto on".
- F3: `docs/overview.md`, `internal/hubreconcile/` row: "`lym config` write" now reads "`lym config` `--set` or `--unset`".
- F2: `contracts/specs/loom-plan-spec.md`, `Per plan` bullet: the verify fixer's exception now also names a failure where only budget findings stand.

F1 and F3 share a file and are one commit (c2ca42d11); F2 is its own commit (ac4a2cb4d).
`lym gate test --guards` passed before the commits.
No test was added or changed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
