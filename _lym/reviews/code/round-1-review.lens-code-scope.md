```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the board entry and to the record's added entries.

**Decisions (goal points and added entries), and the changes that build them**
- G1, the run user: C7 and C16.
- G2, the runner started as root with `CLONE_NEWNET|CLONE_NEWPID` as clone flags and `CLONE_NEWNS` through `Unshareflags`: C1.
- G3, the fresh /proc: C2.
- G4, the 256 MB tmpfs masks from one named list, which the injected set replaces: C2 and C10.
- G5, the bind remount of / read-only: C2.
- G6, the /proc/mounts walk with its skip rules: C2.
- G7, loopback up: C2.
- G8, the uid and gid drop with no supplementary groups, behind the privilege seam: C3.
- G9, orphan reaping as init: C3.
- G10, the root-only install directory: C8.
- G11, the world-readable Go directory: C8.
- G12, run directories of mode 0700 owned by the run user: C7.
- G13, the non-root mode's nested user namespace: C1.
- G14, the fallback to the server's user namespace, reported to the parent when taken: C5 builds the code. Reporting is run conduct, not code; see finding 1 for the forced fallback.
- G15, the bind-mounted stand-in for a second disk mount: C9 and C10.
- G16 (D12), ending a run by killing its PID namespace's init and freeing the slot only once the namespace is empty: C4.
- G17 (D14), ending a cancelled or lost run's runner that way: C4 and C13.
- G18 (Exports), the namespace and mount steps as one function: C2 (`PrepareRunNamespace`).
- Added entry "Septim recordings for D9, D11 and the stand-ins": no change here. The recordings serve D9's probe stand-ins, which belong to farm-start-probes, so this part needs none.
- Added entry "Septim runs Ubuntu 26.04": no change here. It concerns apt and setup, which lie outside this part.

**Changes, and what they trace to**
- C1, `launch.go`, `launch_linux.go`, `launch_other.go`: `runnerAttributes`, `launch.args` and `ParseRunnerArgs`. Traces to G2 and G13.
- C2, `namespace_linux.go` and `namespace_other.go`: `PrepareRunNamespace`, `parseMountTable`, `readOnlyRemounts`, `remountFlags` and `bringLoopbackUp`. Traces to G3–G7 and G18.
- C3, `RunInit`, `reapUntil`, the `CommandsMode` split and `initCommand` in `cmd/lymfarm/main.go`. Traces to G8 and G9.
- C4, `runsession.go`: `endRunner`, plus the removal of `killRunProcesses`, `runEnvKey` and the close-then-grace path. Traces to G16 and G17. The `runner.go` comment and env edits are forced by it.
- C5, `startRunner`'s fallback retry. Traces to G14.
- C6, the `-test-shared-userns` flag, `Options.SharedUserNamespace` and `launch.sharedUserNamespace`, and the gatecli rig passing the flag. Traces to no goal point (finding 1).
- C7, `ensureRunUser`, `createRunUser`, `ramRoot.owner`, `ownSharedDirs` and `runDir.own`. Traces to G1 and G12. `ownSharedDirs` is forced by G8: the run user must be able to write the shared caches.
- C8, `prepareInstallDirs` and `lymdirs.FarmGoDir`. Traces to G10 and G11. The path `/var/lib/lymfarm-go` differs from the `/var/lib/lym-farm-go` in D11's text. The goal point names no path, and the summary explains the difference, so there is no scope finding.
- C9, the `StandIns` bind in `RunInit`. Traces to G15.
- C10, the `-test-mask` and `-test-read-only` serve flags and the runner's `mask` and `read-only` flags. Traces to G4's injected set and to G15.
- C11, `lymbin.StartFarm` granting `CAP_NET_ADMIN`. Forced by G7 under the fallback of G14.
- C12, `farmkit.ProcessesNaming`, the farmlisten and gatecli test rewrites, and the farmserve process-table helpers. Forced by G2, since the PID namespace hides the commands' pids.
- C13, `TestRunnerNamespacesAndMounts`, `ALostClientsRunEndsWholeBeforeItsSlotIsGrantedAgain` and the reworked run-session rows. Trace to G2–G7, G15 and G16–G17, and to the D14 acceptance criterion.
- C14, the `doc.go` and `lymdirs` comment updates. Forced by C1–C8.
- C15, `prepareRAMRoot` serving without a root when the run user fails. Traces to G1, in the failure path of the run-user creation.

**Findings**

1. **MEDIUM**, class `scope`, at `cmd/lymfarm/main.go` (the `-test-shared-userns` flag) and `internal/gatecli/farmrun_integration_linux_test.go:199-201`.
   - The diff adds a test-only selector that always takes the shared-user-namespace fallback, and every gatecli farm test uses it. The record licenses that fallback only "when it is refused".
   - Evidence: the record's Constraints (`decision-record.md:120-122`) and the goal point on the fallback "which the implementation run reports to its parent when it is taken". The flag is in diff 001 (`main.go` hunk at lines 85, 109 and 32-34) and wired in `launch.go` (`sharedUserNamespace`) and `runsession.go:188`. Commit b1388e2c4 adds it with no `Pattern-Departure:` trailer and no recorded parent entry.
   - Effect: the gatecli farm runs no longer exercise the nested user namespace, and their commands hold the server namespace's ambient `CAP_SYS_ADMIN` over the RAM root.
   - Fix: defer to the parent for a ruling, or have the resize in the low-free-space rows (`internal/gatecli/farmattempt_integration_linux_test.go:49`) happen from the server's namespace rather than from a run, and drop the flag.

No goal point lacks a change that builds it.

Tool calls: none.
