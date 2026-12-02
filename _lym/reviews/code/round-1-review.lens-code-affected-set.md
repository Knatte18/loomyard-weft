```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff I traced what reads, asserts or describes it, and checked whether the diff leaves any of those wrong.

**Per-change affected set**

1. **farmserve `runShell` set to `/bin/bash`.**
   - `runner.go:134` reads it through `baseEnv`: covered.
   - The test pin `runner_integration_linux_test.go:238` now says `/bin/bash`: covered.
   - `farmserve/doc.go:194` is updated: covered.
   - `pattern/PATTERN-gate-farm.md` names no SHELL value: nothing to change.
   - The `SHELL=/bin/sh` lines in `docs/research/gate/*.md` are measurement reports, so they are exempt.
   - No spec or PATTERN entry names the value.
2. **`proc.ErrNoUserBus` and the early return in `capProcessMemoryPlatform`.**
   - `proc/doc.go` and the `processscope.go` doc of `CapProcessMemory` list the new cause: covered.
   - The only production caller is reed's `capMemory` seam (`reedengine/lock.go:135`), which handles the new case.
   - The `gatecli` and `gaterun` `ErrMemoryCap` sites go through `RunMemoryCapped` and `runScoped`, not `CapProcessMemory`, so they are unaffected.
   - The proc test was renamed and extended. The old name survives only in `docs/research/speed/test-time-measure-2026-11-27/report.md`, a measurement report, so it is exempt.
   - The farm unsets `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS` (`farmserve/runner.go:43`), matching `userBusEnvPrefixes`: consistent.
3. **Reed logs the no-user-bus cap failure at Info.**
   - The `panememory.go` function doc is updated: covered.
   - The `reedengine/doc.go:61-62` package doc is **not updated** (F1).
   - The `panememory_test.go:1` file header is **not updated** (F2).
   - The renamed reed test has no other references.
4. **The loomcli `loggedInAccountEnv` helper and the two driver tests.**
   - The helper's comment matches the code it relies on: `claudeHomeDir` reads HOME, `UserStateDir` reads XDG_STATE_HOME, `seedNumbers` scans `.claude-account<n>`, and `loggedIn` stats `.credentials.json`.
   - The helper repeats two names that claudeengine owns as literals (F3).
   - `RunWithEnv` appends to `os.Environ()`, and exec keeps the last duplicate, so the fixture values win.
5. **Commit messages.**
   - Each code commit carries a `Root-Cause:` trailer.
   - There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed for a rename into a table that keeps the old assertion as a row.
   - No PATTERN changes are declared, so none need landing.

**Findings**

- **F1 — LOW, consistency, `internal/reedengine/doc.go:61`.**
  The package doc still says a pane the cap cannot reach "launches uncapped with a Warn naming the cause".
  Line 62 lists such hosts as one with no memory controller, or Windows.
  Both lines now contradict `panememory.go:52-54`, which logs a host with no user bus at Info.
  Evidence: `internal/reedengine/doc.go:61-62` against `internal/reedengine/panememory.go:52-54`.
- **F2 — NIT, consistency, `internal/reedengine/panememory_test.go:1`.**
  The file header still says the test pins that an uncappable pane "still launches with a warning".
  The test now also pins an Info row (`TheHostHasNoUserBus`), and the test function itself lost "WithAWarning" from its name.
  Evidence: `internal/reedengine/panememory_test.go:1` and `:62`.
- **F3 — NIT, design, `internal/loomcli/smoke_helpers_test.go:70,74`.**
  The helper spells out `.claude-account1` and `.credentials.json` as literals.
  Those names are claudeengine's own: `numberedConfigDirPrefix` and `credentialsFileName` (`internal/shuttleengine/claudeengine/accountpick.go:16`).
  If either is renamed, the test fails loudly rather than silently, so this is a nit under `PATTERN-code-conventions`' named-constant rule.

Tool calls:
1. Grep for the renamed test names, the old SHELL value and the no-cap message across Go, md and yaml files. My context lacked the full reference set.
2. Grep the reed and proc docs, specs and PATTERN files for the cap-failure logging level. My context lacked the reed package doc.
3. Read `reedengine/doc.go:53-63`, grep specs and PATTERN for SHELL, and list files naming the renamed tests. This confirmed the stale doc text and the remaining references.

I created no throwaway repositories.
