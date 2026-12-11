---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The count also requires record.Placement.Machine == farm, beyond the proposed Choice.FarmFirst check: a farm-first choice that falls back to this machine keeps its choice with Machine local (internal/gatecli/farmroute.go:261), and the help text says the count is of runs placed on the farm."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (`9709e4b02`, fixed differently): `internal/gatecli/report.go` adds `farmFirstRuns` to `reportGroup`.
  It is counted after the tier-run switch when the record's placement is on the farm and its choice is farm-first, and printed as `farm_first_runs` in each row.
  `reportCmd`'s Long help and `runReport`'s doc comment each gain one sentence on the count.
  The added `Machine == farm` condition keeps a farm-first choice that fell back to this machine out of the count.
  `TestGateReport` gives the septim s4 record a farm-first placement on the farm, and the local s4 record a weighed local placement.
  The farm row expects `FarmFirstRuns: 1`.
  Red-checked: with the increment replaced by `+= 0`, `TestGateReport/every_group_in_slug,...` and `TestGateReport/a_since_drops_a_record_started_before_it` failed with `FarmFirstRuns:0` against a want of 1; restored, and tier0 of `./internal/gatecli ./internal/hubgeom` passed.
- **F2** (`a6ed984f7`): `notePlacement` logs `"farm_first", choice.FarmFirst` after `"pinned"`.
- **F3** (`9b4de0456`): the `placeOn` comment lists auto, local, farm or farm-first.
- **F4** (`038d9f1e1`): `readFarmSetting` calls `readBeamSetting(primeOnlyChain(prime), dobbyengine.GateHostKey)` directly, dropping the unreachable error branch; the doc comment is kept.
- **Self-check fix** (`5dbe26d64`): `internal/gatecli/doc.go`'s Report section names `farm_first_runs`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the package doc's Report section did not name `farm_first_runs` — fixed (`5dbe26d64`).
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
