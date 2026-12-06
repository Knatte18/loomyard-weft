```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each surface the diff changes, list what calls, reads or asserts it, and find any member the diff leaves wrong.

**Per change, the set I found:**

1. **`startInNamespaces` now returns an error that wraps both starts' errors when the fallback also fails.**
   - `probeNamespaces` (`internal/farmserve/probe.go:225-240`) wraps that error with `%w` under "a runner's namespaces, mount steps or seccomp filter failed". Covered: the new text sits inside that prefix, so `TestStartProbes` row `ANamespaceStepThatFailsRefuses` (`probe_integration_linux_test.go:131`) still matches.
   - `startRunner` → `runSession` (`internal/farmserve/runsession.go:261-265`) only logs the error. Covered.
   - Nothing outside `launch.go` reads the error with `errors.Is` or `errors.As`. `refusesUserNamespace` runs only on the nested start's error, before the two are combined. Covered.
   - No Go code outside `launch_test.go` matches "user namespace of its own" or "in the server's user namespace". `gatecli/pair.go:553` and `cmd/lymfarm/main.go:129` key on the exit code and on `ErrMachineProbe`, which is unchanged. Covered.
   - Docs: the `doc.go:271` line was added, and the `startInNamespaces` doc was updated. The `startRunner` doc (`runsession.go:323`) is still accurate. Covered.
2. **New `lymbin.StartUnprivilegedFarm` and the `startFarmProcess` refactor.**
   - `PATTERN.md:71` and `pattern/PATTERN-test-isolation.md:191-197` are updated. Covered.
   - The `farm_linux.go` file header is updated. Covered.
   - The package doc in `internal/testkit/lymbin/lymbin.go:6` states the exemption bound as "the start of a built `lymfarm` or its start script in an unprivileged user and mount namespace". It does not name the new start as the test's own user with no capability. **Not covered** (finding 1).
   - No code enforces "only through `lymbin.StartFarm`": a grep finds the name only in `PATTERN.md`, the background file and `farm_linux.go`. Nothing to update.
   - `lymbin` has no farm file for other platforms, so no stub is needed. Covered.
   - The `startFarmProcess` failure message is now shared by both starters. **Not covered** for the unprivileged start (finding 2).
3. **`export_test.go` gains `StartInNamespaces`, and its file header is updated.** Only `launch_test.go` uses it. Covered.
4. **New `TestStartProbes` row.** The test is self-contained and nothing else reads it. Covered.
5. **Repository rules.**
   - The directive declares no PATTERN changes, so nothing is owed under "Declared PATTERN changes landed".
   - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and no existing assertion is loosened.
   - No stencil changes.

**Findings:**

1. **Severity:** LOW. **Class:** consistency. **Location:** `internal/testkit/lymbin/lymbin.go:6`.
   - **Summary:** The package doc's exemption bound still covers only a start "in an unprivileged user and mount namespace". The diff widened the same bound in `pattern/PATTERN-test-isolation.md:192-193` to add "or as the test's own user with no capability", but left this doc stale.
   - **Evidence:** `lymbin.go:4-6`, against diff piece 004 at lines 191-193 of the background file.
2. **Severity:** LOW. **Class:** consistency. **Location:** `internal/testkit/lymbin/farm_linux.go:62`.
   - **Summary:** `StartUnprivilegedFarm` now shares the failure message "the test needs a host that allows an unprivileged user namespace". The unprivileged start creates no namespace, so a failure there points at the wrong cause.
   - **Evidence:** `farm_linux.go:49-50` (`SysProcAttr{Setsid: true}`) and `farm_linux.go:61-62`.

I created no throwaway repositories.

**Tool calls:**
1. Grepped for every use of `StartFarm` outside tests and for docs on the start probe and namespace fallback. The manifest had no doc, stencil or enforcement set.
2. Listed `lymbin`'s files and grepped for consumers of the new and old error text. I needed other-platform stubs, the package doc's location and string matchers in other packages.
3. Read `lymbin.go`'s package doc and `startRunner`'s caller. The manifest had neither the doc's exemption wording nor how the run path consumes the error.
