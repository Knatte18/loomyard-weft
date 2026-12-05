```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

| Behaviour the diff adds or changes | Test that pins it |
|---|---|
| A run's commands see the install directory masked, through `Run` → `serverFileMasks` → runner | `TestRunnerNamespacesAndMounts`, `installdir` = "" (full path through a real server started from its install directory) |
| A run's commands see the RAM root's tree and build stores masked | Only the `ServerFileMasks_*` subtests in `TestRun`, which call the helper. No run checks that it sees `trees` or `builds` empty. Partial cover. |
| A runner clears its ambient capabilities, so a command cannot unmount a mask | `TestRunnerNamespacesAndMounts`, `capeff` / `capamb` = 0 |
| The server refuses to start as root | `TestProbeNotRoot` checks the helper alone. No test fails if `ProbeMachine` stops calling `probeNotRoot`. Wiring not covered. |
| `pair --ssh` refuses a root destination | `TestFarmPair`, the `ssh://root@127.0.0.1:1` refusal (`start` uses the same `resolveSSHTarget`) |
| A package name written into the batch script must be a Debian name (no injection) | `TestFarmSetupPackages`, the refusal rows |
| The setup script authorizes the key for `lymfarm` under `restrict` and never for root, and turns root login off | `TestRenderFarmSetupScript`, its want and forbidden substrings |
| The setup script's migration (remount a tmpfs the farm user does not own, stop the root server) | None. The script logic is held by review alone. |
| The stores are created before any run; a kept tmpfs is reused and not resized | `TestServerReusesItsRAMRoot`, the entries and the mount kept as it was |
| A provision serves without a lacking package, and a git below the floor refuses it | `TestRun` rows `ALackingPackageIsServedWithout` and `AGitBelowTheFloorRefusesTheProvision` |
| A lease queued behind a held provision is refused with its cause | `TestALeaseThatWaitsForAProvisionHeldByAnUpdateIsRefusedOnceTheServerEnds` (it replaces the deleted integration test; no overlap with `update_test`, which covers `provision()` alone) |
| `ProvisionState` without `installed` | `TestDecodePairing` (the `Loosened-Check` trailer names the field removal, which holds up) |

**Findings**

1. **MEDIUM, design. No run-level test that the tree and build stores are masked.**
   - Location: `internal/farmserve/serve.go:204-206` (`serverFileMasks`) and its use in `Run`, `serve.go:180`.
   - The stores hold other hubs' trees and kept builds, and runs now share the server's uid. A break in how `Run` adds the store masks would let one hub's run read another hub's code, and no test would fail.
   - `TestRunnerNamespacesAndMounts` asserts only that the install directory is masked: `internal/farmserve/namespace_integration_linux_test.go:56-57` and `:76` (`installdir`).
   - `ServerFileMasks_*` in `internal/farmserve/serve_test.go:589-603` checks only the helper's return value.
   - Fix: add `ls -A` facts for `&lt;RAM root&gt;/trees` and `&lt;RAM root&gt;/builds` to `TestRunnerNamespacesAndMounts`.

2. **LOW, consistency. Narrow per-helper test that the broad test could hold.**
   - Location: `internal/farmserve/serve_test.go:589-603`, the `ServerFileMasks_TheInstallDirectoryAndTheRAMRootsStores` and `ServerFileMasks_TheInstallDirectoryAloneWithNoRAMRoot` subtests.
   - `TestRunnerNamespacesAndMounts` already pins the install-directory mask end to end (`namespace_integration_linux_test.go:76`).
   - Once finding 1's store facts are added there, the helper rows are redundant: merge them into `TestRunnerNamespacesAndMounts` and drop the `ServerFileMasks` export from `export_test.go`.

3. **MEDIUM, design. No test fails if `ProbeMachine` stops calling the root probe.**
   - Location: `internal/farmserve/probe.go:94`, `probeNotRoot(os.Geteuid())` inside `ProbeMachine`.
   - `TestProbeNotRoot` (`internal/farmserve/probe_test.go:441-450`) calls the helper with literal uids, so deleting the call from `ProbeMachine` still passes every test.
   - This guard is the board entry's security requirement, that the farm never runs as root.
   - Fix: give `ProbeMachine` the effective uid as a value it can be handed, such as a field of `Probes` that tests set to 0, and assert a refusal naming `lymfarm` from `ProbeMachine` itself. That would replace the helper test.

The setup script's migration branch has no executable test. It is generated batch and shell meant to run on a Windows farm, so no row in the lens list fits it, and I raise no finding.

Tool calls:
1. `sed` of `namespace_integration_linux_test.go:20-50` and `:76-140`: to see whether the namespace test reaches the masks through a real server's `Run`. My context had only the diff hunks.
2. `sed` of `namespace_integration_linux_test.go:50-75`, plus a grep for `InstallFarm` callers: to confirm the test's install directory is the binary's directory, and so is masked by `Run`.

I created no throwaway repositories.
