# Cut the drift CLI tests to the wiring the engine does not prove

The integration tests of `internal/driftcli` built the binary and drove the `drift` verbs through cases that `TestRunCapture` and `TestCheck` in `internal/driftengine` already hold.
The CLI tests now keep only what the built verbs show.

## What changes

- `check_integration_test.go`: `TestCheck_PrintsTheFindings` and its three scenarios become `TestCheck_PrintsTheUnexpectedCell`, one flow with no subtests.
  It keeps the wiring: the verb takes a scratch current capture, prints the changed cell with its case, old value and new value, and leaves the tracked drift files unchanged.
  - The skip before Drift-Expect is proven by the `TestCheck` row "a row before Drift-Expect skips as not sealed yet and reports no baseline fault".
  - The missing-baseline fault is proven by the row "a missing baseline directory with no capture record is a baseline fault naming defer".
    `CheckBaseline` reads only the baseline directory, so the capture record the CLI case kept does not change the rule.
  - The findings text is proven by the row "an unexpected cell is listed with case, identity, old and new value".
- `capture_integration_test.go`: the failed-capture subtest of `TestCapture_OutlivesCaller` no longer checks the refusal's text or the reason's wording.
  The `outcomeCase` rows of `TestRunCapture` prove those through `FailedCaptureError`.
  The subtest still checks that the detached child logs the capture's failure as its last envelope.
- `checkresult_test.go`: `TestCheckResultWouldPass` becomes `TestCheckResult`.
  Its rows now also assert the `skipped` and `faults` fields the `drift check` verb prints.
  The printed skip and faults stay tested after the two scenarios above are cut, in process and without a built binary.
- `anchor_integration_test.go` uses the package's `writeDriftConfig` and `writeRunStatus` helpers in place of inline copies.

## Kept as wiring

No `driftengine` test proves these, so they stay:

- a detached capture that outlives its caller, and a capture ended by a teardown's end of owned processes;
- the capture taken after the parent's upstream tip is merged, which reads the branch point from the merge record;
- the capture child's refusal outside the anchored directory, the commands running in the anchored directory, and the hub env module beneath the step's own env;
- `drift amend`'s refusals of an unknown slug and an unreadable entries file.

## Figures

The package's `_test.go` files, counted with `wc -l`: 888 lines before, 805 after.
`TestCheck_PrintsTheFindings` loses its three subtests, and no new top-level test is added.

## Merge danger

**Door:** two-way
**Blast radius:** driftcli
