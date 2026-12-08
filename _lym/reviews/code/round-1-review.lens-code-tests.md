```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and judge whether the diff's new tests are narrow or contradict each other.

**Critical behaviours and the tests that pin them**

1. **The launcher restricts itself before it starts anything** (seccomp filter, no_new_privs, a write outside the grants denied). Pinned by `TestArea/StartBootsAServerInsideTheDomain` (`internal/areacli/area_test.go:645-663`). Only on a kernel with Landlock ABI 9 and a reachable user bus; it skips everywhere else.
2. **The attach client restricts itself before it becomes tmux.** Pinned by `TestArea/AHostAttachRunsItsClientUnderTheArea` (`area_test.go`, part 2, lines 368-393): NoNewPrivs, and the session bus answers EACCES. Same kernel limit as 1.
3. **The rule list holds lym's whole grant list, the former tenter defaults included.** Pinned by `TestRuleset` (`internal/areaengine/ruleset_test.go:46-87`, tier 0), with literal rights as expected values.
4. **Only the shipped ruleset's access on the hub's creel directory: TestArea contradicts it.** `ruleset_test.go:67` pins full write (`writeDir`) on that directory, and tenter maps `write` to every right except execute and connect. `TestArea/APaneWritesOnlyTheGrantedDirectories` (`area_test.go:868-871`) still expects EACCES for a regular file written there. The restored test fails on the only kernel it runs on; see finding 1.
5. **No process inside an area can write the grant list file.** Pinned at the kernel by `area_test.go:862-868`, which denies a write under `configDir/lym`. The verb's own refusal inside an area (`configGrants`, `configarea.go:116-122`) has no test. The kernel denial is the guard that matters, so this is no finding.
6. **`lym area start` and the supervisor read grants from the file only, ignoring a hub's `area.yaml` grants.** Pinned by `TestAreaCLI/TheGrantListIsSetFromAHostShellOutsideTheHub` (`cli_test.go:272-295`), through `lym area show`, which calls the same `LoadGrants(p.grantsFile())` as start and supervise. `TestArea` also grants a file through the verb and reads it from a pane (`area_test.go:760-764`).
7. **A refused write leaves the grant list file as it was.** `writeGrants` runs `ParseGrants` before `WriteGrantsFile` (`configarea.go:213-219`). Only the mixed-key refusal is tested (`cli_test.go:293`), and it refuses before any read. No test writes an invalid grant over an existing file and checks the file is unchanged. A break corrupts the file, and every later start then refuses; see finding 2.
8. **The retired `area.grants` is read by no load.** Pinned by `TestGrants/TheAreaConfigHoldsNoGrantList` (`grants_test.go:76-82`) and by the `hubOwn` check in `TestAreaCLI`.
9. **Rules fail closed when none arrive, or the empty list.** `tenter.Restrict(nil)` grants nothing. No test covers the decode-failure path. It is a single refusal path, and `TestArea` pins the main path, so this is no finding.

**Findings**

1. **BLOCKING, design.** Location: `internal/areacli/area_test.go:868-871`, against `internal/areaengine/ruleset.go:70` and `internal/areaengine/ruleset_test.go:67`.
   - Summary: the restored `TestArea` asserts that the hub's creel directory "takes the daemon's socket and no other file" (`wantProbe EACCES write creelDir/probe-file`). The ruleset now grants `write` there, which tenter maps to `HandledAccess &^ AccessResolveUnix &^ AccessExecute` (tenter `internal/grants/grants.go:22`), so make-reg and write-file are allowed. The probe answers `ok`, and the test fails on every kernel that runs it.
   - Evidence: `ruleset.go:70` (`builder.add(geom.HubCreelDir, []string{grantWrite}, ...)`); `ruleset_test.go:67` (`writeDir`); `area_test.go:871`.
   - The two tests contradict each other. Either the rule goes back to make-socket and remove-file only, or the assertion and its comment change.
2. **MEDIUM, design.** Location: `internal/areacli/configarea.go:191-220` (`writeGrants`).
   - Summary: no test pins that a grant list write `ParseGrants` refuses leaves an existing grant list file unchanged. A break corrupts the file, and every later area start then refuses.
   - Evidence: `cli_test.go:272-295` tests only a good write and a refusal on a mixed key or flag.
   - A row in `TestAreaCLI/TheGrantListIsSetFromAHostShellOutsideTheHub` would hold it: set `grants.extra.access=[own]`, expect the refusal, and reload `LoadGrants` to find `extra` still a read grant.
3. **LOW, design.** Location: `internal/areacli/cli_test.go` (diff part 3, lines 80-85), `ShowPrintsTheGrantsAndTheirContract`.
   - Summary: a narrow test that asserts only that the `path_grants` and `contract` keys appear, which is a "something came back" check. `TestAreaCLI/TheGrantListIsSetFromAHostShellOutsideTheHub` already runs `lym area show` and could carry the `contract` key check as one more assertion. `TestArea` checks the contract's contents.
   - Evidence: `cli_test.go`, diff part 3, lines 80-85 and 60-66.

Throwaway repositories created: none.

Tool calls:
- grep of `internal/areacli/cli_test.go` for grant-list write and refusal tests, plus `tiergate`: my context had only the diff hunks of `cli_test.go`, not its whole set of grant-list tests.
