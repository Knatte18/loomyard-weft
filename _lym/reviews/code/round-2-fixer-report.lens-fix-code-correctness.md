```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over commit 2a97f39ed, which adds `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` and moves the rig setup into `newDotnetFarmRig`.

**[MEDIUM] The new tier2 test probably passes with the defect in place**
- Changed text: `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`, in `internal/gatecli/farmdotnet_integration_linux_test.go`.
- Summary: the test cannot show the fault it is named for.
- Evidence: the `lymbin.StartFarm` source in my context (`internal/testkit/lymbin/farm_linux.go:36-43`) maps only the test's own uid, `ContainerID: os.Getuid()`, into the farm's user namespace. The farm server therefore runs as a non-root uid, and it runs every command as that same uid.
- Effect on the fix: the review's own focus answers say `prepareInstallDirs` runs only when `!opts.NonRoot`, and the repair of a kept copy lives in `storeToolchain`. Owner bits suffice for the server's own uid, so closed modes (`0700`) do not stop the dotnet run. The test would pass on the pre-fix code.
- Not checked: I did not read `serve.go`, so I cannot say whether `NonRoot` is set in this rig. Nothing in my context shows a way to run a root-mode farm with a separate run user.
- Consequence: the test is a regression guard for the farm's umask path only in the sense that it runs. The fixer cannot claim a red-check, and I see no red-check in the transcript. The `dotnet is not on PATH` skip in the gate run confirms the test never ran on this machine.

**[LOW] The umask comment is not a doc comment**
- Changed text: the comment above the test, "The farm process keeps the umask of the test process that starts it, ...".
- Summary: it does not begin with the test's name, and it states that the test is serial, not the reason a reader would look for.
- Evidence: the comment sits directly above `func TestFarm...Umask077...` without naming it. The skill's rule is "A test that is not parallel says why in a comment", and the comment does say why.
- Impact: cosmetic. The substance is correct.

**Checked, no finding**
- **Refactor, name shadowing:** `dotnetFarmRig` embeds `*farmRig`, which has a method `gate`, and the struct also has a field `gate`. The field is at depth 0, so it shadows the promoted method. This is legal, and `go vet ./internal/gatecli` passed.
- **Refactor, closure:** the closure calls `rig.gate(callEnv(...))` on the local `*farmRig`, not on the struct, so it does not recurse into itself.
- **Refactor, old test:** it destructures `hubCache, restore, gate` from the rig. The promoted fields it still uses (`rig.prime`, `rig.records`, `rig.startFarm`, `rig.machine`, `rig.server`, `rig.ramRoot`) resolve. The order of calls (`Require`, `Parallel`, skip, setup) is unchanged.
- **Umask scope:** `syscall.Umask(0o077)` is set after `restore(t)` and before `startFarm`. `t.Cleanup` restores it, and it runs after the farm's own cleanup because cleanups run in LIFO order.
- **Parallel tests:** the test is serial, so parallel tests of the package stay paused until it ends. That is safe.
- **Assertions:** the `Host`, `Passed` and `Failed` checks are exact, and the `Host` check also catches a silent local fallback.

No throwaway repositories created.

Tool calls: none. My context already held every changed file and the review.
