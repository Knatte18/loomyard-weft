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
---

## Changes

- F1 (`loop.go`): the `HubSlots` seam doc, `hubCapHeld` doc and `hubRead` doc name the resume of parked runs as proposed.
- F2 (`doc.go`): the hub read line says at most one read in the resume and one in the start step.
- F3 (`parked_test.go`): the two cap subtests are one table-driven subtest with a `beam.max_runs` row and a `beam.hub_max_runs` row, as proposed.
  Red-check: with the `running >= cfg.MaxRuns` check and the `hubCapHolds` check in `resumeParkedRuns` disabled,
  both rows of `TestParkedRuns/with_more_parked_runs_ready_than_free_slots_under_either_cap_only_as_many_as_are_free_resume` failed,
  resuming `a b c` and `a b` instead of `a b` and `a`. Both breaks were restored; `git diff` showed only the intended changes.
- F4 (`_lym/landing/summary.md`): `**Blast radius:** hub`; `lym loom validate-description` passes.
  This file lies under `_lym` and is not committed by this round.
- F5 (`starts.go`): the `hubCapHolds` doc names a parked run's resume; the log lines are untouched.

Commits: one per finding (F1, F2, F3, F5), then one for the self-check findings below,
then one for the gate finding: the `hubRead` doc in `loop.go` broke mid-sentence at a fixed column,
so it is now two sentences, one per line.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the two edited `loop.go` doc lines passed 120 characters. Fixed as proposed by breaking them at the clause boundary.
- fix-consistency, LOW: `doc.go` lines on a failed hub read and held starts still named starts alone. Fixed as proposed.
- fix-consistency / fix-proposal (merged), LOW: the `summary.md` test bullet named the removed subtest. Fixed as proposed.
- fix-affected-set, LOW: `starts.go:122` said the hub is read "once per tick". Fixed as proposed, now "once in this step".
- fix-proposal: no other findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
