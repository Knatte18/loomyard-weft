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

# Fixer report, code round 1

## Changes

- F1 (`7957b18cc`): the study's preamble `outcome` and its `docs/research/README.md` entry now record that the listing hub's orch may defer a run's drift baseline.
- F2 (`b5dd8499a`): the `sandbox_hubs` comment in `internal/creelconfig/template.yaml` now names the orch's right.
- F3 (`3236e65c0`): the comments of `permits` and `mayWrite` in `internal/sandboxhub/sandboxhub.go` state their own contracts.
- F4 (`1be059b18`): the admission sentences in `internal/strandbroker/doc.go`, `pattern/PATTERN-strand-broker.md` and `internal/sandboxhub/doc.go` now include the orch in the sentence that says "only".
- F5 (`28c902d24`): `sandboxCallerScope` refuses an orch under `RuleCaller` only when the request names a row an orch does not send; its comment says so.
- Outside the findings (`3236e65c0`): the guard test `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on the change under review, because no `main` reached `sandboxhub.Permits`.
  `RunMayWrite` now passes `Permits` to `mayWrite`, and `MayDefer` passes a new `permitsWithOrch`, with the same behaviour as before.
  The guard passes.
- Self-check (`959ca44b4`): the comment of `RunMayWrite` states its own contract.

No test was added or changed, so no red check applied.
Each commit followed a green `lym gate test --guards` run.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `RunMayWrite`'s comment described itself through `Permits`: fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
