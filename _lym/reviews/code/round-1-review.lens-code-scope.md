```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, and its `## Goal` holds three points:
- **G1 (Seen):** on the farm, `TestFarmPair` fails because `ssh -G` refuses `/etc/ssh/ssh_config.d/*` as "Bad owner". Inside the farm's user namespace, root-owned files read as owned by the overflow uid.
- **G2 (Idea):** weigh `-F none` in each test against a fix in the farm sandbox, for example mapping host root.
- **G3 (Where):** the `ssh -G` call is production code (`internal/gatecli/farmssh.go:98`), so a test-side `-F none` would change what the verb checks. The fix more likely belongs in the farm sandbox's user namespace.

**Per change:**
- **C1** builds G1 and G3. It is the new owned-copy mount step: the `MountSteps.OwnedCopies` field (`internal/farmserve/launch.go:31-36`), `coverWithOwnedCopy` (`internal/farmserve/namespace_linux.go:97-148`), the loop in `PrepareRunNamespace` (`namespace_linux.go:68-72`), and the `named` term in `readOnlyRemounts` (`namespace_linux.go:160-163`). It fixes the sandbox and leaves the production `ssh -G` call alone, as G3 asks.
- **C2** builds G1. `DefaultMountSteps` copies `/etc/ssh/ssh_config.d` (`launch.go:42-48`), which is the directory the Seen error names.
- **C3** is forced by C1. It carries the step from server to runner: the `runnerFlagOwnedCopy` constant, `ParseRunnerArgs` and `modeArgs` (`launch.go:19`, `launch.go:85-88`, `launch.go:157-159`). Without it the step never reaches the runner.
- **C4** is forced by C1 and C6. It is the `-test-owned-copy` serve flag and its command doc (`cmd/lymfarm/main.go` diff lines 9-10 and 18-21). It follows the same pattern as the existing `-test-mask` and `-test-read-only` flags, because test servers replace the default steps (`main.go:272`).
- **C5** is forced by C1. It updates the docs C1 would leave stale: `internal/farmserve/doc.go` (diff lines 248-254) and the doc comments of `PrepareRunNamespace` and `readOnlyRemounts`.
- **C6** is forced by C1. It adds a row to `TestReadOnlyRemounts` (`namespace_linux_test.go:44`), plus the `rootOwnedFile` helper and the owned-copy check in `TestRunnerNamespacesAndMounts` (`namespace_integration_linux_test.go` diff lines 92-138).

**Per decision:**
- **G1:** built by C1 and C2.
- **G2:** settled by C1 and C2. It takes the sandbox option over a per-test `-F none`. The "maps host root" variant is not taken: the change description says an unprivileged server cannot map host root. G2 lists options rather than requiring one, so this is no gap.
- **G3:** built by C1. The fix lives in the runner's sandbox, as a mount-namespace copy that compensates for the user-namespace mapping. G3 says "more likely", so it does not require a change to the mapping itself.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point is built or settled.

Tool calls: none.
