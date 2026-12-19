---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds. The proposed clause says a landed run's line is batched, but the line of a landed motif run and of a landing that changed no file of its parent branch is a hand-back (internal/dobbyengine/landnotice.go, rememberRuns) and always wakes the orch, so the comment now limits batching to a non-motif landing that changed a file."
---

## Changes

- F1, fixed differently: `internal/dobbyengine/template.yaml`, the `land_notice` comment, commit `dbbef3fb9`.
  It now says the batched report takes only the line of a landing that changed a file of its parent branch, bar a motif run's, when `beam.orch_wake_batched` lists `landing`, and that every other line wakes the orch.
  The proposed text was not used, for the reason above.

No test was added or changed, so no red-check applies.

`lym gate test --host local --guards ./internal/dobbyengine` passed before the commit, and `lym loom lint-comments` reported nothing.
The same call without `--host local` was refused, because the farm on septim runs a different `lym` build from this hub's.

## Self-check

The three forks all returned a report and raised no finding.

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
