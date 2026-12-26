---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, `internal/boardengine/outsidesteps.go`: the verb pattern of the worktree step also matches "spin up", "tear down", "clean up" and "throwaway", "temporary" or "scratch" worktree, as proposed (commit `5444722cd`).
- Self-check follow-up, same file: the pattern also matches "spun up", "tore down" and "torn down" (commit `dce659fba`).

No test was added or changed, so there was nothing to red-check.
`lym gate test --guards ./internal/boardengine` passed before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, "spin up" and "tear down" omit their irregular past forms: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
