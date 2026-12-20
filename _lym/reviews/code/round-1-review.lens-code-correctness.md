```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the driftcli test diff. I traced every changed function and branch.

**Per function or branch: the case I ran, and whether it is correct**

- `anchor_integration_test.go`, the inline drift-config write replaced by `writeDriftConfig`. Case: the hub has no config dir yet, so `MkdirAll` makes it and `WriteFile` writes the YAML. The calls match the removed lines one for one (`capture_integration_test.go:123-132`). Correct.
- `anchor_integration_test.go`, the local `writeStatus` replaced by `writeRunStatus` (Drift-Await blocked, then Drift-Verify running). Case: the lock dir is missing, so it is made, and `state.WriteJSON` writes the same `shedengine.Status`. The calls match the removed closure (`capture_integration_test.go:135-145`). The dropped `state` import is unused afterwards, and `configengine` is still used for the env file. Correct.
- `capture_integration_test.go:221`, the failed-capture subtest that now discards the verb's envelope.
  - Case: the verb starts the child, reads the record before it fails, and returns OK. `waitFor` then sees failed. `ReadCapture` passes with `found`, and the child-envelope prefix built from `rec.Reason` matches. Correct.
  - Case: the record already reads failed with `rec.Pid == pid`, so the verb returns `FailedCaptureError` (`cli.go:240-241`). The test ignores the envelope and still passes. Correct as written, but nothing is asserted on this branch (finding 1).
  - Case: the verb errors after it starts the child, such as a `ReadCapture` I/O error at `cli.go:236-238`. The record still goes failed and the test passes, so the wrong error goes unseen (finding 1).
  - Case: `rec.Reason` is empty. `wantError` opens `...failed ()`, which the child's `FailedCaptureError` text also opens with. Consistent.
- `capture_integration_test.go:225`, `ReadCapture` now checked only for `err` and `found`. Case: a record that is found but in another state cannot reach this line, because `waitFor` at `:222` already required failed through `drift status`, and no later capture overwrites it in this subtest. Correct.
- `check_integration_test.go:72-130`, `TestCheck_PrintsTheUnexpectedCell` as one flow.
  - Order: seed, then `writeRunStatus` Drift-Verify, then `UpdateScope` with `AwaitedAt` now, then `entryCount`, then `snapshotTree`, then the verb. The snapshot is taken after the scope write and before the verb, the same order the removed `seed` then `check` closures used. Correct.
  - Case: `UpdateScope` fails, so `t.Fatal`. Correct.
  - Case: the verb returns no `check` body. `body` is nil, `unexpected` is nil, and `Fatalf` reports "want the one changed cell". Correct.
  - Case: the verb adds no scratch capture, so `entryCount == captures` and `Errorf`. Correct.
  - `err =` reuses the `err` declared at `:80`. Correct.
- `checkresult_test.go:295-342`, the `TestCheckResult` rows run through `checkResult` (`cli.go:159-179`):
  - `AnUnexpectedCellFails`: clearable, the failing check is true, `would_pass` is false, faults is `{}`, skipped is `""`. Matches.
  - `...BesideARecordsFaultFails`: false, `{records}`. Matches.
  - `...BesideASealFaultFails`: false, `{seal}`. Matches.
  - `ACaptureFaultBesideASealFaultFails`: the capture fault makes the check fail, so false, `{seal, capture}`. Matches.
  - `...BesideABaselineFaultPasses`: not clearable, so true, `{baseline}`. Matches.
  - `...UnderASkipPasses`: true, skipped `"scope off"`, `{}`. Matches.
  - `ARecordsFaultAlonePasses`: true, `{records}`. Matches.
  - The comparisons hold. `got["skipped"] != tt.wantSkipped` compares an interface holding a string with a string, which is correct. `reflect.DeepEqual` of a non-nil empty `map[string]string` with `map[string]string{}` is true. The cell in `unexpected` has `Expected` and `Unchangeable` both false, so `Unexpected()` counts it (`check.go:79-87`). Correct.

**Findings**

1. MEDIUM, design. Location: `internal/driftcli/capture_integration_test.go:221`. The failed-capture subtest discards the envelope of `lym drift capture`, so the verb's branch for a capture that already failed is no longer checked anywhere. That branch is `FailedCaptureError` returned at `cli.go:240-241`, and an unrelated error after the child started is no longer caught either.
   - Evidence: `capture_integration_test.go:221` calls `lymRun(t, bin, pair, "capture")` with the result unused, and `cli.go:236-243` holds the branches that go unseen.
   - The comment at `:219-220` still describes the refusal as something the verb does, yet nothing checks it.
   - A cheap restore: after `ReadCapture`, when `!env.OK`, assert that `env.Error` opens with `"drift: the baseline capture ended failed (" + rec.Reason + ")"`.

Outside my lens: `checkResult`'s `"findings"` key is no longer asserted by any driftcli test. That is the handler's to judge for scope.

I made no tool calls and created no throwaway repositories.
