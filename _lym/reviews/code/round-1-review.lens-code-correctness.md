```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function, branch and error path the diff adds or changes, run a concrete case through the code and report any wrong result, misreported error or inconsistent state left on a failure path.

**Cases run**
- `promptCacheTTLEnv("1h")` returns a new two-key map each call. An empty TTL can't reach it, because `resolvePromptCacheTTL` validates the value first. Correct.
- **`Prepare` env merge, effort absent:** `subagentEffortEnv` returns nil, and `maps.Copy` with a nil source does nothing, so the env is the two TTL keys. Correct.
- **`Prepare` env merge, effort `medium`:** the keys don't overlap, so the env has three keys and the order can't clobber either TTL. Correct.
- **`Prepare` with the scope disabled:** `sessionScopeFor` returns the zero scope, and `Env` is set after that, so the TTL keys still land. Correct.
- **`Prepare` with the scope enabled:** `resolveSessionScope` never sets `Env`, so the assignment overwrites nothing. Correct.
- **`Prepare`, steps after `buildSettings`:** `sessionScope` is embedded with `json:"env,omitempty"`, and `settingsDoc` has no other `env` field. `addReadOnlyEditDeny` (readonly.go:85) and `addStatusLine` (settings.go:289) both round-trip through `map[string]json.RawMessage` and keep every key. Nothing later drops `env`. Correct.
- **`Prepare` on resume:** it rewrites `settings.json` in the run directory, and `buildResumeCmd` names that same path, so the resumed session gets the env. Correct.
- **`OpenLaunch` with a board:** `scope.Env = ttlEnv` goes into `buildOpenSettings` and then `addStatusLine`, which keeps it. Both lines name `settingsPath`. Correct.
- **`OpenLaunch` without a board, lym resolving:** the file holds the env and the status line, and both lines name it. Correct.
- **`OpenLaunch` without a board, lym not resolving:** `statusLine` is empty, so the file holds `{"env":{...}}` alone. `settingsPath` is set, so fresh and resume both carry `--settings`. Correct. The open directory is now always created, but `shuttleengine/open.go:153` already removes `sessionDir` when the strand fails to add.
- **`writeStandaloneOpenSettings`, `addStatusLine` failure:** the error is assigned to the named `err`, so the deferred `RemoveAll` runs. Correct.
- **`writeStandaloneOpenSettings`, `WriteFile` failure:** the `err` inside the `if` is shadowed, but `return "", fmt.Errorf(...)` sets the named return before the defer runs, so the directory is removed. Correct. `json.Marshal` of a `map[string]string` can't fail, so that branch is dead but harmless.
- **`command_test` env check:** reads `dir/settings.json` and compares the whole env with `maps.Equal`. The status-line key count of 2 matches the env plus `statusLine`. Correct.
- **`subagents_test`:** the exact-map comparison of three keys rejects the old effort-only env. Correct.
- **Smoke test, no request lines:** `asked` is empty, so `len(asked) != 1` and the test fails. It can't pass vacuously that way. Correct.
- **Smoke test, a mix of `1h` and `5m`:** `len == 2`, so it fails. Correct.
- **Smoke test, the project layer never read:** see finding 1. Not correct as proof.

**Findings**

1. **Severity:** MEDIUM. **Class:** design.
   - **Location:** `internal/shuttlecli/smoke_cachettl_test.go:43-88`.
   - **Summary:** nothing in the test shows the `5m` project-settings layer was in effect. If Claude Code never applied that file's env in the forged hub (for example an untrusted workspace, or a cwd other than `hub.prime`), every request would still ask for `1h`. That `1h` would come from the pane-line export, which also covers webster, so the test would pass on the pre-change code too.
   - **Missing control:** no case asserts the project layer took effect, such as a run whose own TTL is `5m`-free failing under it, or a pre-change run being seen to fail. The change description says the test "ran once against this change and passed", with no failing run before it.
   - **Evidence:**
     - smoke_cachettl_test.go:46-53 writes the project settings.
     - The pane exports `1h` at command.go:387-388 (`buildLaunchCmd`).
     - smoke_cachettl_test.go:86 accepts any all-`1h` set.

No other correctness defect turned up in the changed functions. One thing outside my lens, not caused by the diff: at `shuttleengine/open.go:146-149`, a failed marker `MkdirAll` after `OpenLaunch` leaves `sessionDir` behind.

I created no throwaway repositories.

Tool calls:
1. `addReadOnlyEditDeny`, `sessionScopeFor` and the `go.mod` Go version: I needed to know whether anything after `buildSettings` drops `env`, whether the scope helper presets `Env`, and whether `strings.SplitSeq` is available.
2. `shuttleengine/open.go` around the `OpenLaunch` call, plus a search for project-settings writers: I needed the cleanup path for the now always-created open directory, and whether lym writes `.claude` settings into worktrees.
