```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: I checked which test pins each behaviour the diff adds, and whether the new tests are narrower than they need to be.

**Per behaviour, the test that pins it**
- `farmlisten.UnreadToolchainCause` builds the cause and the way forward for each toolchain kind (go, dotnet, python with and without a build command, node-dist): `TestUnreadToolchainCause`, `internal/farmlisten/state_test.go:95-129`. Its expected values are literals, so the test does not compute them the way the code does.
- `State.ToolchainCause` passes the build command into the unread-anchor way forward: `TestToolchainCause`, row `AnAnchorWithNoReadableToolchainNamesWhatItLacksAndTheBuildStep`, `internal/farmlisten/state_test.go:75-77`.
- `farmBar` keeps a run local, with a printed cause, when the worktree's toolchain is unread, and it checks this before the dependency check: `TestFarmBar_AnUnreadableToolchainStaysLocalNamingTheBuildStep`, `internal/gatecli/farmroute_test.go:178-197`.
- `farmBar` returns `printed == false` for every other bar, so those bars still print only when the call asks for the farm: none. `TestFarmBar` throws the flag away with `got, _ := farmBar(...)` at `internal/gatecli/farmroute_test.go:170`. This is only a stderr line, not a critical behaviour, so the missing test is no finding on its own; finding 1 covers it.
- `placeRun` prints when `printed || asksForFarm()`: none. This is a stderr line only, not critical, so no finding.
- `worktreeTree.build` carries the build command into `ToolchainCause` (`farmattempt.go`, `farmroute.go:386`): none. This is message plumbing, not critical, so no finding.
- `anchorToolchainLine` in `lym gate farm pair`, and the `toolchain_unread` envelope key: none. It is a message no other code reads, and the change description says so. Not critical, so no finding.
- The node-dist way forward that `TestNodeDistRoot` stopped asserting (`node_test.go:116`) is still held exactly, with no looser check, by `TestUnreadToolchainCause` row `NodeFromAnOfficialTarball` (`state_test.go:117-118`). The behaviour moved out of the error by design, so this is no loosened check.

**Findings**

1. Severity LOW, class `consistency`, at `internal/gatecli/farmroute_test.go:178-197`.
   `TestFarmBar_AnUnreadableToolchainStaysLocalNamingTheBuildStep` is a narrow test that `TestFarmBar` could hold as one more row.
   Evidence: `TestFarmBar` already has a `pythonHub` config, a `junit` tier and a per-row `execution` (`farmroute_test.go:48-50`, `121-128`). It needs only a `toolchainErr` field, which settles `exe.toolchainErr` in `toolchainOnce`, and a `wantPrinted` field.
   Fix: add those two fields to `TestFarmBar` and move the case in as a row. Assert `printed` on every row in place of `got, _` at `farmroute_test.go:170`, so the rows also pin that every other bar keeps `printed == false`.

Tool calls:
- Read `internal/gatecli/farmroute_test.go:20-137`, the table structure of `TestFarmBar`. My context held only the diff hunks of that test, not its rows and fields.

No throwaway repositories created.
