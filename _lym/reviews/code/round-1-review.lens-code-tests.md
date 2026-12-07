```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for the test that fails if it breaks, and checked for narrow tests that should be merged.

**Per critical behaviour, the test that pins it**

1. An absolute `LYM_STATE_HOME` wins over `XDG_STATE_HOME`, a relative one is ignored, and `UserStateHome` answers the base: pinned by `TestUserStateDir` (`internal/standalonestate/standalonestate_test.go:405-453`). Its new rows are `AbsoluteLymStateHomeWinsOverXDG` and `RelativeLymStateHomeIgnored`.
2. `Derive` reads the same base through `stateHomeFromEnv`: `TestDerive_StateDir` (`standalonestate_test.go:28`) has no `LYM_STATE_HOME` row. The helper it shares is pinned through `UserStateDir` in item 1. A missing row for one case is no finding.
3. `areaengine.Env` sets `LYM_STATE_HOME` from the roots and drops the host's value: pinned by `TestEnv`. The main row has the host value `/host/state` and wants `/home/u/.local/state`. The subtest `TheRootsOverrideTheHostValue` keeps the name through `KeptNames` and still wants exactly one entry with the roots' value (`env_test.go:72-92`). The rename from `AreaDirOverridesTheHostValue` loosens nothing.
4. The supervisor hands the host's state base to the area (`areacli/inside.go:132-152`, `StateHome: stateHome`): **no test**. If it breaks, lym calls inside the area read and write their per-user state under Claude's `claude-state`. See finding 1.
5. `tmuxkit` clears `LYM_STATE_HOME` so a test's `XDG_STATE_HOME` decides: **no test**. `TestSetEnv` (`tmuxkit_test.go:51-80`) asserts the `XDG_*`/`TMPDIR` values but never that `LYM_STATE_HOME` is unset. If this breaks, a suite run inside an area writes the host's real lym state. See finding 2.
6. A Claude launch inside an area exports `XDG_STATE_HOME=<area>/claude-state`, and none outside: pinned by `TestPrepare_ExportsTheResolvedAccount` (`accountenv_test.go:258-272`) for `Launch.Cmd` and `Launch.ResumeCmd`. The open-session path through `statement()` (`command.go:549`) has no in-area case in `TestOpenLaunch`. A missing export there only stops Claude writing its own state; nothing is lost or corrupted, so no finding.
7. `AreaWriteDirs` picks write path grants inside `{area}` and leaves out read grants, grants outside the area and patterns: pinned by the new subtest `TheAreaWriteDirsAreTheWriteGrantsInTheAreaDirectory` (`grants_test.go:53-66`). It sits inside the broad `TestGrants`, so it is not a narrow test to merge.
8. The default grant `claude-state-home` exists: pinned by the extended loop in `TestGrants` (`grants_test.go:46`).
9. `makeAreaWriteDirs` creates the directories at start without following a link: no test, neither in `TestArea`/`TestAreaCLI` nor through `mkdirBeneath` in `areacli` tests. A break means the grant takes effect one start later, or a `mkdir` goes through a link; neither loses data or corrupts a record. It is a missing single-case test, so no finding.

**Narrow tests to merge:** none. Every test the diff adds or changes is a row or subtest of an existing broad test (`TestUserStateDir`, `TestEnv`, `TestGrants`, `TestPrepare_ExportsTheResolvedAccount`).

**Findings**

1. **MEDIUM, design.** `internal/areacli/inside.go:132-152` (`supervise`, the `StateHome` root): no test pins that the area's processes get the host's state base as `LYM_STATE_HOME`.
   - `TestEnv` only shows that `Env` copies whatever `roots.StateHome` holds.
   - If the supervisor's wiring broke (unset or empty `StateHome`), `Env` would write an empty `LYM_STATE_HOME`, which `stateHomeFromEnv` ignores as relative (`standalonestate.go:157-163`). lym calls run from a Claude session's tools would then resolve their state under the exported `XDG_STATE_HOME=<area>/claude-state`, splitting the hub registry and the Claude account records away from the host's.
   - Evidence: a grep for `LYM_STATE_HOME`/`StateHome` in tests finds only `areaengine/env_test.go` and `standalonestate_test.go`.
   - Fix: an assertion in an existing area-tier test, `TestArea` (`internal/areacli/area_test.go:561`), that a process inside the area sees `LYM_STATE_HOME` equal to the host's `UserStateHome`.
2. **MEDIUM, design.** `internal/testkit/tmuxkit/tmuxkit.go:613` (`setTempEnv`, `os.Unsetenv(lymStateHomeEnv)`): no test pins the clearing.
   - It is the only guard that stops a suite run inside an area from writing the host's real per-user lym state, because `LYM_STATE_HOME` beats every test's own `XDG_STATE_HOME`.
   - `TestSetEnv` (`internal/testkit/tmuxkit/tmuxkit_test.go:51-80`) checks the variables `setEnv` sets but not this one.
   - Fix: in `TestSetEnv`, `t.Setenv("LYM_STATE_HOME", "/host/state")` before `setEnv(dir)`, then assert `os.LookupEnv("LYM_STATE_HOME")` reports it unset.

No throwaway repositories created.

Tool calls:
1. Grepped the tmuxkit, areacli, areaengine and claudeengine test files and `TestDerive` for assertions on the diff's behaviours. The manifest held the diff's test hunks but not the surrounding tests.
2. Read `TestSetEnv`, the account lines of `TestOpenLaunch` and the names of the area start tests. They had to be read to judge whether they pin the clearing, the open-session export and `makeAreaWriteDirs`.
