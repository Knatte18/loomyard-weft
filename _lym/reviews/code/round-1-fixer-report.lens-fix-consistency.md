```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the change set.

Two LOW findings.

- **LOW — `internal/reedcli/placewindowchild_integration_test.go:329-345`.** The new `Request.PrimeWorktree`, which `placementRequest` sets from `primeName`, has no assertion in that test. The test already checks `ParentTitle` and `OtherBoltDirs`, which are siblings of this field.
  - **Risk:** if the field is dropped, `homeIsCounted` no longer excludes the prime, and no test notices. `TestStandInAnchor` covers only the predicate, not this wiring.
  - **Rubric:** this is a coverage gap, and it guards placement correctness without losing data. Under the rubric it is a finding only if you judge it critical; I rate it LOW.

- **LOW — `internal/kwinplace/flow.go` (`placeLocked`).** There is no flow-level test of the changed log fields. I found no test that asserts on `anchor_from` or `anchor`, so the F2 change is untested. The behavior is log-only, so this is borderline and minor.

I found no other twin left stale:
- `StandInAnchor` has only one production caller, `flow.go`, and both test callers were updated.
- `placementRequest` is the only constructor of `kwinplace.Request`.
- `doc.go` and the `StandInAnchor` doc comment agree with the code.
- The `places.go:173` and `doc.go:33` "stand-in" mentions still hold.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `placementRequest`, `anchor_from` and the doc phrase across `internal` and `docs`. My context lacked the callers, tests and docs outside `kwinplace` that could pin the changed names.
