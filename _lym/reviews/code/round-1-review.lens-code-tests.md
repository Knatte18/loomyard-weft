```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **The prelude leaves the hard core limit as the caller had it.** This is the defect the commit's Root-Cause trailer names: `ulimit -c 0` lowered the hard limit to 0.
   - Pinned by `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff`, through its new assertion that a child of the shell reports `"0 "+wantHardCoreLimit` (`internal/gatecli/tierrun_spawn_test.go:360-362`).
   - The old prelude fails that assertion: the child would print `0 0` against the test process's own non-zero hard limit.
   - The assertion is only weak when the test process itself already runs under a hard limit of 0. That needs an outer shell that ran the old `ulimit -c 0`; a gate shell no longer does that.
   - The shell inherits the test's limits. The test passes an environment of `PATH` only, so `runScopedPlatform` takes the direct `startAndWait` path (`internal/proc/memorycap_linux.go:176-177`). A `systemd-run --user --scope` start would inherit from the caller too.
2. **A process under a gate shell writes no core dump by default (soft limit 0).** Pinned by the same test in two places:
   - the soft value `0` in the same assertion;
   - the command-line check for `" -c ulimit -S -c 0; until "` (`tierrun_spawn_test.go:357`).
   - The command-line check is still needed. A test process that already runs at soft 0 hands that value on, so the child's soft reading alone cannot show the prelude's effect. The doc comment at `tierrun_spawn_test.go:281-283` says this.
3. **A root-mode farm server in a user namespace can start under a gate shell.** `LimitCoreDumps` lowers the hard limit to 1. Pinned by `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (`internal/gatecli/farmdotnetrootmode_integration_linux_test.go:62-66`):
   - it no longer skips through `skipUnderHardCoreLimitBelowOne` under a gate shell;
   - it is `//lym:only upkeep`, so it runs only there;
   - the tests that already existed already cover this behaviour.

**Test economy:** the diff adds no new test. The core-limit check is one assertion inside the broad test that already exists, and it does not duplicate the command-line check: each catches a regression the other misses.

**Findings:** none.

Tool calls:
- Read `runScopedPlatform` in `internal/proc/memorycap_linux.go`, to confirm the scoped shell inherits the test process's rlimits. The manifest showed only the wrapper `RunScopedVia`.

No throwaway repositories created.
