Task: check that the fix covers every member of the sets F1 and F2 rest on.

no findings

- **F1** (callers of the gate closure whose exit-code failure loses the run records): the `gate` closure in `newDotnetFarmRig` is the only place the change was needed. Its callers are `farmdotnetumask_integration_linux_test.go:28`, which wants exit 0 and so reaches the changed `Fatalf`, and `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`. Both go through that one closure. Two similar `Fatalf` sites outside it still print no records, at `farmrun_integration_linux_test.go:286` and `farmmodules_integration_linux_test.go:140`. They belong to other tests the review did not name and the fix did not touch, so they are not findings.
- **F2** (statements in the change description about the rerun causes or the farm record): `summary.md` lines 6, 13 and 21 are the only places that mention the empty `Host`, the rerun or the farm attempt's record. The rewritten text and line 13 agree with each other, and lines 6 and 21 stay true under the two routes.

Throwaway repositories created: none.

Tool calls:
1. `grep` for "want exit", `rig.gate(` and the rig names across `internal/gatecli` tests, to list the callers and the sibling `Fatalf` sites. My context held only the one test file.
2. `grep` over `_lym/landing/` for the rerun and `Host` wording, to confirm no other statement needed the F2 rewrite.
