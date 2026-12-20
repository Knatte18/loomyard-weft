---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report — code review, round 1

## Changes

- F1 (commit 8a4c703cf): added a flow step to `TestGateTest_ScopeFlows` in `internal/gatecli/scopes_integration_test.go`.
  Its tier0 command edits `docs/note.md` without committing, and the step wants a passing run that records nothing.
  The review's two unverified facts were run: the step passes as written.
  It fails when the dirty result of `verifytree.DirtyPaths` is ignored in `stillOnTree`.
  Red check: with that break, the tier1 run of the flow failed at the new step, reporting a whole green record.
- F3 (commit b7df6335f): removed the `wantShortage` field from `fallbackCase`; the check now wants an empty shortage.
  The assertion's expected value is the same as before for every row, so it got no separate red check.
- F4 (commit 9b20b3243): gave `opening` and `boundary` their own comments in `TestCounters`.
- F5 (commit b14dc3cdc): left the constants after each `iota` in `internal/gatecore/tiershare.go` bare.

Verification: `lym gate test --guards ./internal/gatecli ./internal/gatecore` passed.
`lym gate test --tier 1 ./internal/gatecli` filtered to `TestGateTest_ScopeFlows` and `TestFallbacksOverAScriptedFarm` passed.
Both ran over the four fixes together, before they were committed one by one.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
