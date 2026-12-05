```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, name the test that pins it, and flag narrow or loosened tests.

**Per critical behaviour, the test that pins it**

1. **The area is on only while the area file exists and `area.enabled` is on.** This rule feeds the guard, the area verbs, the registry and the boot.
   - Pinned by the `TestProcScopeHoldsProcess` rows `IsAreaHub_AreaFileAndSwitchOn`, `IsAreaHub_AreaFileAndSwitchOff` and `IsAreaHub_SwitchOnAndNoFile` (`internal/areaengine/inside_test.go:243-245`).
   - Also pinned by `TestAreaOff/AreaFileWithTheSwitchOnIsOn` (`internal/hubregistry/area_test.go:170`) and `TestAreaCLI/TheAreaIsOnOnceItsSwitchIsOn` (`internal/areacli/cli_test.go`, piece 003:131-134).
2. **A hub stays an area hub while a scope of its area holds a process, whatever the file or switch.**
   - Pinned by `IsAreaHub_NoFileAndProcessInPaneScope` (`inside_test.go:246`).
   - That row reaches the same branch `file.go:211-214` takes when the switch is off, so the case is covered.
3. **A boot with `area.enabled` on and no area file refuses, so the hub never starts outside an area it asks for.** `refuseBootWithoutAreaFile`, reached from `areaBoot` at `internal/hubgeom/areaboot.go:35-39`.
   - None. No test in `hubgeom`, `reedcli` or `cmd/lym` reaches it; a grep for `EnabledKey` in those tests finds only the area-file-plus-switch fixtures.
   - The `SwitchOnAndNoFile` row checks only that `IsAreaHub` answers false, never the boot.
4. **`lym area init` refuses a hub that already has an area file**, so a hand-edited file of grants is never overwritten.
   - Pinned by `TestAreaCLI`'s second `area init`, which asserts `already has the area file` (piece 003:127-128).
5. **A refused supervised relay leaves no run-process record.** This guards run state.
   - Still pinned by `TestAreaCLI/ASupervisedRelayOfNoSupervisorIsRefused`, but the diff loosened its check (finding 2).

**Findings**

1. **MEDIUM, design.** `internal/hubgeom/areaboot.go:35-39`: nothing tests the new boot refusal for a hub whose switch is on with no area file.
   - Without the refusal, reed starts tmux itself for a hub that asked for an area, so the hub runs outside it.
   - If the refusal broke, no test would fail.
   - Evidence: the grep over `internal/hubgeom/*_test.go`, `internal/reedcli/*_test.go` and `cmd/lym/*_test.go` matches only fixture lines (`hubgeom_test.go:581`, `areahubrefusal_integration_test.go:52`).
   - Fix: add a row or assertion to an existing broad boot test. Set `area.enabled` on with no area file, and assert the boot refuses naming `lym area init`.
2. **MEDIUM, consistency.** `internal/areacli/cli_test.go`, `ASupervisedRelayOfNoSupervisorIsRefused` (piece 003:140-151): the assertion was widened, and the new form can fail when nothing is wrong.
   - The test used to assert the run-process directory holds no record. It now asserts only that the set is the same before and after the relay.
   - The range carries no `Loosened-Check:` trailer: commit `f36b9e16c` has a subject line and no body.
   - The record `recordsBefore` takes belongs to a background push the switch write started in an earlier subtest. If that push finishes between the two reads, the sets differ and the test fails though nothing is wrong, which is wall-clock dependence.
   - Fix: wait on a signal, or poll with a deadline, until the push's record is gone before the relay, then keep the original assertion of an empty directory. Otherwise give a `Loosened-Check:` trailer with a measured cause, and settle the push first.

No narrow-test findings. The new `TheAreaIsOnOnceItsSwitchIsOn` step sits inside the broad `TestAreaCLI`, the `IsAreaHub` cases are rows of the existing table, and the other test edits only add the switch to existing fixtures.

Outside my lens: the new `t.Skip` calls for non-Linux (`inside_test.go:188`, `hubregistry/area_test.go:172`) break `PATTERN-test-speed`'s rule that no test skips by design. That is for the affected-set lens or the handler.

No throwaway repository created.

Tool calls:
1. A grep of the test files for `OpenRegularBeneath` callers, for tests of the boot refusal with no area file, and for symlink tests in slack, which the manifest did not cover.
2. A grep of `slackcli/wiring_config_test.go` for symlink coverage of the no-link config read, and of `cli_test.go`'s `mustRun` and relay step setup, to judge the race.
