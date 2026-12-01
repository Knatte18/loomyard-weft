```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, name the test row that pins it, or report that none does.

**Behaviour → pinning test**
1. Runner is its PID namespace's init, with a fresh `/proc`: `TestRunnerNamespacesAndMounts` `init` row.
2. Network namespace with loopback alone, up: `TestRunnerNamespacesAndMounts` `links` row.
3. Mask tmpfs over a masked path (empty, writable, host copy untouched): `TestRunnerNamespacesAndMounts` `masked`/`mask` rows and the host-entries loop.
4. Mask skips a path that does not exist: none.
5. Default mask list (`DefaultMountSteps`): none. It is used outside tests only, and is static data.
6. Bind remount of `/` read-only: pinned only when the package directory lies on the root mount (`disk` row). Otherwise none.
7. Walk remounts disk mounts read-only and keeps their other flags: the `disk` row on the host's real table. A dropped locked flag makes the remount fail and the run with it.
8. An injected read-only path is bound onto itself and remounted read-only: `read-only` row plus the host-entries check that the path stays empty.
9. Walk skip rules:
   - entries at or below `/proc`: exercised only by the host's own table;
   - entries below a mask: none, since the test's mask has no submount;
   - entries a later entry covers: none;
   - memory types not named in the injected set: host table only;
   - entries already read-only: host table only.
10. `parseMountTable` and `unescapeMountField` (octal escapes): none.
11. `-test-mask`/`-test-read-only` flags and the `launch.args` → `ParseRunnerArgs` round trip: `TestRunnerNamespacesAndMounts`.
12. `-uid`/`-gid` args and the uid/gid drop with no supplementary groups: none. The record exempts this (privilege seam, Review criterion).
13. Init reaps orphans: none. No row checks that an orphan's zombie is reaped.
14. Init's exit ends every process left in the namespace: `TestRunnerMode` stdin-close row (`ProcessesWhere(held)` empty after the runner's wait). Also the script-runner rows of `TestRunSession`.
15. Cancel kills the runner: `ACancelEndsTheRunner`.
16. An overdue runner is killed: `AnOverdueRunnerThatIgnoresItsEndIsKilled`.
17. A lost client's run ends whole before the next grant, stray outside the group included: `ALostClientsRunEndsWholeBeforeItsSlotIsGrantedAgain`. This meets the D14 tier1 criterion; `Release` is `conn.Close`.
18. A process that left the group and holds the result pipe does not hold the run: `AProcessThatLeftTheRunnersGroupEndsWithTheRun` row.
19. Runner ends with no result and leaves no process: `ARunnerThatEndsWithNoResultLeavesNoProcess`.
20. `startRunner` falls back to the server's user namespace when the nested one is refused: none. `-test-shared-userns` drives `start(false)` directly, never the refusal-then-retry branch.
21. `-test-shared-userns` lets a run resize the RAM root: the gatecli farm rig's low-free-space rows (`farmattempt_integration_linux_test.go:49`).
22. `LYM_GATE_TEST_PID` is the commands process's namespace pid: `TestRunnerMode` line 6 vs `$PPID`.
23. Root-mode preparation (`prepareRAMRoot` past `NonRoot`, `ownSharedDirs`, `runDir.own`, `prepareInstallDirs` modes 0700/0755, the run-user failure that serves without a root): none.
24. `ensureRunUser`/`createRunUser`: none. The record exempts this (privilege seam).

**Findings**

1. MEDIUM, `design`, `internal/farmlisten/socket_integration_linux_test.go:14-22`, `internal/gatecli/farmrun_integration_linux_test.go:26-28` and `:41-51`. Loosened check with no `Loosened-Check:` trailer.
   - At the review base the command ran `exec sleep 600`, so the checked pid was the sleep itself.
   - Now the command is `echo up &gt; '&lt;pidFile&gt;'; sleep 600`, and `farmkit.ProcessesNaming(t, pidFile)` matches only the wrapping shell, whose argv holds the marker.
   - A sleep that outlives its shell now passes "the run's command ends".
   - No commit in the range (b1388e2c4, 4ef3ef5f0, b79f609c6, 2883a6fd7) carries the trailer.
   - Evidence: diff 002 lines 9-22, diff 005 lines 20-28 and 36-51, the `git log` output.
2. MEDIUM, `design`, `internal/farmserve/namespace_linux.go:563-579`. No row feeds `readOnlyRemounts` a table that exercises the skip rules: below a mask, covered by a later entry, already read-only, memory type outside the injected set. No row tests `parseMountTable`/`unescapeMountField` escapes either. The only coverage is whatever the host's real table happens to hold. The summary's "Not tested" admits this.
3. MEDIUM, `design`, `internal/farmserve/runsession.go:188-194`. The fallback to the server's user namespace after a refused nested one has no row. The rig forces shared mode up front, so the refuse-then-retry branch, its warning, and the reuse of `resultWriter` and the output on the second start are never run.
4. MEDIUM, `design`, `internal/farmserve/serve.go:160-194` and `ramroot.go:69-76, 117-124`. Root-mode preparation has no test:
   - the install directory at 0700;
   - the Go directory at 0755;
   - shared directories created and chowned;
   - the run directory chowned recursively without following links;
   - "a run user that fails yields no root".

   The Constraints exempt only the run-user creation and the uid drop. `prepareInstallDirs` (modes) and `runDir.own` (a no-follow walk testable with the test's own uid) are reachable without root.
5. LOW, `design`, `internal/farmserve/namespace_linux.go:663-684`. No row shows the init reaping an orphan, such as a reparented child's zombie being gone while the run continues. Breaking the `Wait4(-1)` loop to wait for the commands pid alone would pass every test.
6. LOW, `design`, `internal/farmserve/namespace_integration_linux_test.go:361-377`. The `disk` row checks the package directory's mount, which pins the bind remount of `/` only when the repository lies on the root mount. Nothing asserts that `/` itself is read-only.

Tool calls: none.
