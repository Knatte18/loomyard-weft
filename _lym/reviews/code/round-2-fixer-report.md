---
dispositions:
  - id: F9
    disposition: fixed
---

# Fixer report, code round 2

## What changed

**F9** (commit `f92218556`): while the module runs, triage, sweep and triage-conclusion lines go to the worktree's own live orch only.

- `internal/autonomyengine/module.go`: new seam `Deps.LineOrch`; the `Deps.Orch` comment says it takes every mail but a triage item.
- `internal/autonomyengine/handover.go`: `mailOutcome` resolves a `triageKind` item with `LineOrch`, and every other kind with `Orch`.
- `internal/beamcli/dobbyautonomy.go`: `LineOrch: ownLiveOrchStrand(worktree)`, and the function's doc line states both routes.
- `internal/autonomyengine/doc.go`: the package doc states both routes (added beyond the proposed change).
- `internal/autonomyengine/handover_test.go`: each mail's receiver is recorded and asserted.
  Red-checked with `mailOutcome` using `Orch` for every kind: `TestModule_CarriesTheBoardPathAtFull` ran at tier 1 and failed,
  with mails 0, 1 and 2 going to `ly:orch` where `ly:own:orch` was wanted.
  This settles the fact the finding left unverified.
- `_lym/landing/summary.md`: the "Behaviour to know about" bullet states the new routing; `lym loom validate-description` passes.

Commit `b0f838b4c`, from the self-check: the `errNoOrch` message and comment also name a stopped orch as a cause.

`docs/overview.md` and `internal/beamcli/doc.go` are unchanged, as the finding asked.

## Self-check

- fix-code-correctness, LOW (not-sent error names a false cause for a stopped orch): fixed.
- fix-code-correctness, LOW (no test covers the `LineOrch` wiring in `dobbyAutonomyModule`): disputed.
- fix-code-consistency, LOW (same error text and comment): fixed, merged with the first.
- fix-proposal: no findings.

## Disputed

- Self-check finding on the untested `LineOrch` wiring (fix-code-correctness). Ground: `every fix worse`.
  No test in `internal/beamcli` builds `dobbyAutonomyModule` or `newDobbyPrograms` (grep over its `_test.go` files),
  so pinning one wiring line needs a new test that builds a creel client and a live orch.
  The routing decision itself is pinned at the engine's seam (`internal/autonomyengine/handover_test.go`),
  and the wiring is one line, `internal/beamcli/dobbyautonomy.go`, reusing the existing `ownLiveOrchStrand`.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this session; the arbiter's ruling on F2 arrived inside F9's `fix` key.
