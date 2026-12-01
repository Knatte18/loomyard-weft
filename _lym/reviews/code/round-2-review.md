---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: consistency
    location: internal/testkit/lymbin/farm_linux.go#StartFarmAsNamespaceRoot
    summary: The fix for F9 adds lymbin.StartFarmAsNamespaceRoot, a second exported way to start a farm server, which the row ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers uses, against PATTERN-test-isolation's rule that a test starts a farm server only through lymbin.StartFarm.
    fix: "Delete StartFarmAsNamespaceRoot from internal/testkit/lymbin/farm_linux.go and add unix.CAP_SYS_RESOURCE to the AmbientCaps list StartFarm passes to startFarmIn (fold startFarmIn back into StartFarm if it then has one caller), and extend StartFarm's doc sentence on its ambient capabilities to say they also let it write its user namespace's sysctls, such as user.max_user_namespaces. In internal/farmserve/runsession_integration_linux_test.go, row ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers, call lymbin.StartFarm(tb, lowered, stdin, stderr) in place of lymbin.StartFarmAsNamespaceRoot, keeping the sh wrapper that writes 0 to /proc/sys/user/max_user_namespaces before it execs the server. Verified on this host (util-linux 2.41.3, uid 1000): inside `unshare -U --map-current-user`, a shell holding CAP_SYS_ADMIN and CAP_NET_ADMIN as ambient capabilities is refused that write, and one also holding CAP_SYS_RESOURCE writes it, after which a nested `unshare -U` fails with ENOSPC. Unverified: that the row still fails once startRunner's fallback is removed."
  - id: F17
    severity: MEDIUM
    class: design
    location: cmd/lymfarm/main.go#serveCommand
    carries: F4
    summary: Every gatecli farm test still forces the shared-user-namespace fallback through -test-shared-userns (internal/gatecli/farmrun_integration_linux_test.go:199-201, farmRig.startServer), so those runners never run in the nested user namespace the record's Constraints ask for, where the fallback is taken only when the kernel refuses the nested one; only the low-free-space row of TestRunFarmFallsBackAndRerunsLocally needs the server's namespace, to resize the RAM root from its run.
    fix: "Drop the -test-shared-userns flag and its doc line from cmd/lymfarm/main.go, Options.SharedUserNamespace from internal/farmserve/serve.go, launch.sharedUserNamespace from internal/farmserve/launch.go and its wiring in internal/farmserve/connection.go, and the nested condition's use of it in runSession.startRunner (internal/farmserve/runsession.go), so nested is s.launch.nonRoot; drop the -test-shared-userns argument and its comment from farmRig.startServer in internal/gatecli/farmrun_integration_linux_test.go. Move the RAM root resize of the low-free-space row (farmRig.shrinkRAMRoot, internal/gatecli/farmattempt_integration_linux_test.go:32) out of the run: the run's piece writes a marker file and then waits for a second marker; the test, on seeing the first, builds the shrink program and runs it through `nsenter --target <server pid> --user --mount --preserve-credentials --keep-caps <shrink binary> <RAM root>`, then writes the second marker. Verified: nsenter on this host is util-linux 2.41.3 and has --keep-caps, which retains the capabilities granted in the joined user namespace past the exec. Unverified: that the rig exposes the server's pid to that row (startServer returns the *exec.Cmd, but the row calls farmRig.startFarm), that the remount succeeds from the joined namespaces, and that the row still fails once the farm's free-space check is broken."
prior:
  - id: F1
    status: resolved
    answer: The only /proc/[0-9]*/cmdline scan in the tree is farmkit.ProcessesWhere; farmserve's processesWhere is gone and its callers use the kit.
  - id: F2
    status: resolved
    answer: Commit 4e368286 carries 'Pattern-Departure - PATTERN-child-processes' with the reason the fix asked for, and reapUntil's doc says the loop is the commands process's only wait. The reason holds, since a cmd.Wait beside wait4(-1) would lose its status to the loop.
  - id: F3
    status: resolved
    answer: Each check now matches the long-lived process itself (exec tail -f on the pid file, or exec head on a link beside it), as the pid checks at the base did, and commit a0a99880 names the change in a Loosened-Check trailer.
  - id: F4
    status: open
    answer: Ruled in scope by the parent; the rig still passes -test-shared-userns, so it is carried as F17 with class design.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: The row reaches the retry; the way it starts its server is raised as F16.
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [BLOCKING] A second exported farm-server start in lymbin

**Location:** `internal/testkit/lymbin/farm_linux.go#StartFarmAsNamespaceRoot`

**Issue:** PATTERN-test-isolation's entry reads "a farm server started only through `lymbin.StartFarm`", and its background says "A test starts a farm server or its start script only through `lymbin.StartFarm`."
The F9 fix adds `StartFarmAsNamespaceRoot` beside it, which starts the server as uid 0 of a fresh user namespace, and the row `ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers` starts its server through it.
The root mapping exists only so the wrapping shell can write `user.max_user_namespaces`.
A uid-mapped process holding `CAP_SYS_RESOURCE` in its namespace can make that write, which I checked on this host with `unshare` and `setpriv`, so `StartFarm` can serve the row once it also grants that capability.

### [MEDIUM] The gatecli farm rig still forces the shared user namespace

**Location:** `cmd/lymfarm/main.go#serveCommand`

**Issue:** The record's Constraints have the non-root mode start each runner in a nested user namespace, taking the server's namespace only when the kernel refuses the nested one.
`farmRig.startServer` passes `-test-shared-userns` to every gatecli farm server, so none of those runs ever takes the nested path, and their commands hold the server namespace's capabilities.
The only row that needs the server's namespace is the low-free-space row, whose run remounts the RAM root's tmpfs; that remount can move to the test, in the server's namespaces, so the flag and its option can go.
The parent ruled this in scope, so it is carried as fixer work.

## Focus departures

None.
Each focus entry was driven:

- One `/proc/[0-9]*/cmdline` scan exists across packages, `farmkit.ProcessesWhere`; `killExecutablesUnder`'s `/proc/[0-9]*/exe` scan predates the review base.
- The `wait4(-1)` loop came in with 2883a6fd, which has no trailer; 4e368286 carries the Pattern-Departure trailer for it, and its reason holds.
- The process-end checks in the gatecli and farmlisten tests match the exec'd long-lived process, as at the base.
- The gatecli farm tests do not run the nested namespace: F17.
- Root mode: the run user execs `/proc/self/exe`, whose magic link skips the 0700 directory's search check, against a binary `prepareInstallDirs` sets to 0755.
  `ownSharedDirs` hands over everything an earlier server left in the shared directories.
  The install directory is set to 0700 in `Run` before the RAM root is prepared, whatever that preparation does.
- `TestReadOnlyRemounts` pins each skip rule and the `\040` unescape.
  No test pins `remountFlags`' kept-flag set or its atime choice; see Rejected.

## Rejected

- No test pins `remountFlags` (the kept flags, `nosymfollow` included, and the strictatime default), so the F11 fix has no regression row.
  `TestRunnerNamespacesAndMounts` covers it only for the flags the host's mounts carry, since a remount that dropped a locked flag would fail there.
  It is not raised because an incremental round raises only BLOCKING findings.
- The change description's `## Not tested` section is stale.
  It says no test feeds the walk's skip rules a recorded mount table, but `TestReadOnlyRemounts` now does.
  It also says the install directory's mode is untested, but `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` now tests it.
  Its `Run end (D12, D14)` heading and "the design named" also point at the record.
  Not raised for the same incremental-round reason.
- `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` calls `prepareInstallDirs`, which creates `lymdirs.FarmGoDir` on the host when the test user may write `/var/lib`.
  Not raised for the same reason.
- `TestReadOnlyRemounts` holds two hand-edited mount lines.
  The Constraints' "recorded lines only" rule covers the stand-ins behind D9's probe paths, not a parser test, so it is no finding.
