```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens — everything outside the changed lines that the diff's changes force, and whether the diff leaves any of it wrong.

**Per change, the set found:**

1. **`StartRootFarm` now skips when the calling thread has no_new_privs set.** The read happens before the subordinate-range and PATH checks.
   - Its own doc comment, `internal/testkit/lymbin/farm_linux.go:117-119`: updated by the diff. Covered.
   - Its one caller, `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:32` via `startRootFarm`: needs no code change. Covered.
   - That caller's test doc comment, `farmdotnetrootmode_integration_linux_test.go:66`: still lists only "no subordinate range" and "hard core file size limit below 1". It does not name the new no_new_privs skip, which is the very skip this task adds for this test. Not covered (finding 1).
   - Package doc, `internal/testkit/lymbin/lymbin.go:1-12`: covers the newuidmap/newgidmap exemption and the tier rule. The new prctl read spawns nothing and imports nothing new, since `x/sys/unix` was already imported. Covered.
   - `pattern/PATTERN-test-isolation.md:185-200`: names `StartRootFarm` as the only root-mode starter and states the exec bounds, which are unchanged. Covered.
   - `internal/farmserve/sandbox_filter_linux.go:30-56` sets no_new_privs and the seccomp filter, and the filter lets `prctl` through, so the new read works inside a farm run. Covered.
   - `PATTERN.md` and `pattern/`: this round's directive declares no entry changes, so there is nothing to land.
2. **New test file `internal/testkit/lymbin/farm_integration_linux_test.go`.**
   - PATTERN-test-speed: tier1 via `tiergate.Require(t, 1)`. There is no tier build tag, a `lymbin.` reference is allowed at tier1, and the file names one tier. Covered.
   - PATTERN-test-isolation: package `TestMain` (`testmain_test.go`) uses `tmuxkit.Main`, and the external test package shares that binary. Covered.
   - `lymbin.go:12` says "Test files of tier 1 and above alone call the farm functions". The new file is tier1. Covered.
3. **Commit message of 35a51ba24.**
   - The `Root-Cause:` trailer names the missing no_new_privs check, which is the defect the diff removes. Covered.
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.

**Findings:**

1. **LOW, consistency**: `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:66`. The doc comment of `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` lists the conditions under which it skips. The diff makes this test skip under no_new_privs, inside every farm run, but the comment still names only the missing subordinate range and the hard core limit. Evidence: `farmdotnetrootmode_integration_linux_test.go:66`, and `internal/testkit/lymbin/farm_linux.go:123-130`, where the new skip reaches this test through `startRootFarm` at line 32. Fix: add "and under no_new_privs, as inside a farm run" to the skip sentence.

**Tool calls:**
1. Searched for `StartRootFarm`, `newuidmap` and `no_new_privs` across the repo's md, go and yaml files, and read the caller's head: the manifest did not include the docs and rule files that describe the skip, or the caller's file.
2. Read `pattern/PATTERN-test-isolation.md:185-205` and `internal/testkit/lymbin/lymbin.go:1-20`: these were the rule and package-doc lines the search hit, and the manifest did not include them.
3. Read `farmdotnetrootmode_integration_linux_test.go:60-80`: the caller test's doc comment, which lists its skip conditions and was not in context.

No throwaway repositories were created.
