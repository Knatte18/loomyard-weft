---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: internal/shedverbs/loopwait_test.go:352
    origin: lens:code-affected-set
    summary: "No commit of the range carries a `Root-Cause:` trailer, though the board entry asks for a bug fix and commit 29c62d0c1 makes it."
    fix: "Add the trailer to a new commit on the branch, since amending is refused; the commit that fixes F2 can carry it. Trailer text, on one line: `Root-Cause: TestUntilStop_EnvelopeCurrency looked for the loop's pid file as soon as the waiter returned on the envelope, which a spawned loop writes before it removes that file`. Name the test in the commit body too, so the trailer is not read as the cause of the F2 change. No code change is needed."
  - id: F2
    severity: NIT
    class: consistency
    location: internal/gatecli/farmrun_integration_linux_test.go:157
    origin: lens:code-affected-set
    summary: "The comment on `farmRig.ownToolchains` says the field must be set to have the listener send its toolchain, which holds only for Go."
    fix: "In internal/gatecli/farmrun_integration_linux_test.go, replace the comment line `// It must be set to have the listener send its toolchain.` with `// It must be set to have the listener send this machine's Go.`"
---

The diff makes both changes the board entry asks for, and nothing in it acts on the installed Go.
The two findings concern a missing commit trailer and one comment.

### [MEDIUM] The race fix has no `Root-Cause:` trailer

**Location:** internal/shedverbs/loopwait_test.go:352

**Issue:** `git log` with `%(trailers)` over the range prints no trailer for `29c62d0c1` or `f6558123f`.
The rubric makes that a finding when a decision record alone asks for a bug fix,
and `docs/overview.md:1883` says the fix's commit carries the trailer.
The body of `29c62d0c1` does state the cause, and the code confirms it, so only the trailer is missing.

### [NIT] The `ownToolchains` comment claims too much

**Location:** internal/gatecli/farmrun_integration_linux_test.go:157

**Issue:** `linkInstalledGo` puts only Go in the shared directory.
The .NET rig (`farmdotnet_integration_linux_test.go:183`) and the Python rig (`farmpython_integration_linux_test.go:221`) leave the field unset,
and their listeners still send their toolchains, because `sendsToolchain` in `lymnet/farmcaller/provision.go` sends whatever the farm lacks.

## Focus answers

1. **Can anything act through the link on the real installation? No.**
   - A farm whose Hello lists the version is sent nothing, and `toolchainVersions` follows the link when it looks for `bin/go`, so the version is listed.
   - If a distribution of that version did arrive, `openToEveryUser` walks from the link itself, sees a symlink and changes no mode.
     `os.RemoveAll` on the target would remove only the link.
   - `removeToolchainStaging` matches only `.incoming-*`, and the server's lock files lie in the parent directory.
   - The cleanup in `internal/testkit/testmain/main.go` and the sweep in `internal/lymtemp/sweep.go` change modes only on real directories, and removal takes the link alone.
2. **Is the link's path the one the listener and server look up? Yes.**
   - The test and the listener both call `CallerToolchain`, which pins `GOTOOLCHAIN=local` and so reports the `go` on PATH, whatever a go.mod names.
     The listener inherits the test process's PATH, so a downloaded toolchain gives both the same answer.
   - The directory name comes from `netdirs.FarmToolchainDirName`, as the server's does.
   - A development Go whose version fails the language's version pattern is not listed, and the listener then offers it as it did before the change.
3. **Does `TestFarmWorktreeFlowsOnOneLiveFarm` still send a toolchain, and would it fail otherwise? Yes.**
   - Its rig starts one server, after the field is set.
     Without the flag, `serveOptions` puts the toolchains in `<test root>/toolchains`, as the field's comment says.
   - `findToolchain` refuses a run whose named version is absent there.
     The run would then not count as one on the farm, and the test checks the host of its records.
4. **Did any other test or comment depend on the send to the shared directory? No test did.**
   - No test reads the log lines of a send.
     The outdated comment in `TestFarmLeaseFlowsOnOneLiveFarm` is removed, and F2 is the one comment left that says too much.
5. **Is the loop race what the test's comment says? Yes.**
   - `runLoop` writes the envelope at `internal/shedverbs/loop.go:430` and removes the pid file after it.
     The waiter leaves the file alone while the loop holds its lock.
   - `w.exits.Wait` returns after the spawned loop has ended, which covers the removal.
     The in-process rows have ended before the waiter looks, and the first row spawns no loop.
   - `TestWaiterFlow` checks the pid file too, but its spawn already waits for the loop to end.
     No other assertion read in that file shares the race.
6. **Is the study's new outcome right? Yes.**
   - It names the two things done and the four not acted on, all of which the report raises.
     The preamble and the index entry agree, and the report's body is unchanged.

## What was run

- `lym gate test --tier 0 --host local ./internal/shedverbs` with `TestUntilStop` and `TestWaiterFlow`, 20 times over: 800 passed, none failed.
- `lym gate test --tier 1 --host local ./internal/gatecli` with the lease, worktree and authentication farm tests: 31 passed, none failed.
- No file of the installed Go carries a modification time after 2026-12-23.

The race itself was not reproduced; its cause is read from the code.
The Python and .NET farm tests were not run.
