# Card 16 — farm-packages-move

**Rename:**
- `internal/farmlisten/accept.go` -> `lymnet/farmlisten/accept.go`
- `internal/farmlisten/bootstrap.go` -> `lymnet/farmlisten/bootstrap.go`
- `internal/farmlisten/channel.go` -> `lymnet/farmlisten/channel.go`
- `internal/farmlisten/doc.go` -> `lymnet/farmlisten/doc.go`
- `internal/farmlisten/drain.go` -> `lymnet/farmlisten/drain.go`
- `internal/farmlisten/forward.go` -> `lymnet/farmlisten/forward.go`
- `internal/farmlisten/forward_integration_linux_test.go` -> `lymnet/farmlisten/forward_integration_linux_test.go`
- `internal/farmlisten/peer_linux.go` -> `lymnet/farmlisten/peer_linux.go`
- `internal/farmlisten/peer_other.go` -> `lymnet/farmlisten/peer_other.go`
- `internal/farmlisten/relay.go` -> `lymnet/farmlisten/relay.go`
- `internal/farmlisten/relay_linux_test.go` -> `lymnet/farmlisten/relay_linux_test.go`
- `internal/farmlisten/relay_test.go` -> `lymnet/farmlisten/relay_test.go`
- `internal/farmlisten/release.go` -> `lymnet/farmlisten/release.go`
- `internal/farmlisten/release_test.go` -> `lymnet/farmlisten/release_test.go`
- `internal/farmlisten/repin.go` -> `lymnet/farmlisten/repin.go`
- `internal/farmlisten/run.go` -> `lymnet/farmlisten/run.go`
- `internal/farmlisten/run_test.go` -> `lymnet/farmlisten/run_test.go`
- `internal/farmlisten/socket.go` -> `lymnet/farmlisten/socket.go`
- `internal/farmlisten/socket_test.go` -> `lymnet/farmlisten/socket_test.go`
- `internal/farmlisten/state.go` -> `lymnet/farmlisten/state.go`
- `internal/farmlisten/state_test.go` -> `lymnet/farmlisten/state_test.go`
- `internal/farmlisten/support_test.go` -> `lymnet/farmlisten/support_test.go`
- `internal/farmlisten/tentpeer_linux_test.go` -> `lymnet/farmlisten/tentpeer_linux_test.go`
- `internal/farmlisten/tentpeer_other_test.go` -> `lymnet/farmlisten/tentpeer_other_test.go`
- `internal/farmlisten/testmain_test.go` -> `lymnet/farmlisten/testmain_test.go`
- `internal/farmlisten/update.go` -> `lymnet/farmlisten/update.go`
- `internal/farmlisten/update_test.go` -> `lymnet/farmlisten/update_test.go`
- `internal/gateslot/farmlease.go` -> `lymnet/farmlisten/lease.go`
- `internal/farmlisten/cargolock.go` -> `lymnet/farmcaller/cargolock.go`
- `internal/farmlisten/cargolock_test.go` -> `lymnet/farmcaller/cargolock_test.go`
- `internal/farmlisten/dependencies.go` -> `lymnet/farmcaller/dependencies.go`
- `internal/farmlisten/dependencies_test.go` -> `lymnet/farmcaller/dependencies_test.go`
- `internal/farmlisten/export_test.go` -> `lymnet/farmcaller/export_test.go`
- `internal/farmlisten/language.go` -> `lymnet/farmcaller/language.go`
- `internal/farmlisten/language_test.go` -> `lymnet/farmcaller/language_test.go`
- `internal/farmlisten/node.go` -> `lymnet/farmcaller/node.go`
- `internal/farmlisten/node_launch_linux_test.go` -> `lymnet/farmcaller/node_launch_linux_test.go`
- `internal/farmlisten/node_test.go` -> `lymnet/farmcaller/node_test.go`
- `internal/farmlisten/npmlock.go` -> `lymnet/farmcaller/npmlock.go`
- `internal/farmlisten/npmlock_integration_test.go` -> `lymnet/farmcaller/npmlock_integration_test.go`
- `internal/farmlisten/npmlock_test.go` -> `lymnet/farmcaller/npmlock_test.go`
- `internal/farmlisten/provision.go` -> `lymnet/farmcaller/provision.go`
- `internal/farmlisten/provision_caller_test.go` -> `lymnet/farmcaller/provision_caller_test.go`
- `internal/farmlisten/provision_frames_test.go` -> `lymnet/farmcaller/provision_frames_test.go`
- `internal/farmlisten/provision_test.go` -> `lymnet/farmcaller/provision_test.go`
- `internal/farmlisten/pymarker.go` -> `lymnet/farmcaller/pymarker.go`
- `internal/farmlisten/rust.go` -> `lymnet/farmcaller/rust.go`
- `internal/farmlisten/rust_test.go` -> `lymnet/farmcaller/rust_test.go`
- `internal/farmlisten/toolchaincause_test.go` -> `lymnet/farmcaller/toolchaincause_test.go`
- `internal/farmlisten/uvlock.go` -> `lymnet/farmcaller/uvlock.go`
- `internal/farmlisten/uvlock_test.go` -> `lymnet/farmcaller/uvlock_test.go`
- `internal/farmlisten/testdata/npmlock/sources.txt` -> `lymnet/farmcaller/testdata/npmlock/sources.txt`
- `internal/farmlisten/testdata/npmlock/vitest-workspace.package-lock.json` -> `lymnet/farmcaller/testdata/npmlock/vitest-workspace.package-lock.json`
- `internal/farmlisten/testdata/npmlock/vitest-workspace/package.json` -> `lymnet/farmcaller/testdata/npmlock/vitest-workspace/package.json`
- `internal/farmlisten/testdata/npmlock/vitest-workspace/packages/halve/package.json` -> `lymnet/farmcaller/testdata/npmlock/vitest-workspace/packages/halve/package.json`
- `internal/farmlisten/testdata/uvlock/README.md` -> `lymnet/farmcaller/testdata/uvlock/README.md`
- `internal/farmlisten/testdata/uvlock/pydantic.uv.lock` -> `lymnet/farmcaller/testdata/uvlock/pydantic.uv.lock`
- `internal/farmlisten/testdata/uvlock/tree-sitter-analyzer.uv.lock` -> `lymnet/farmcaller/testdata/uvlock/tree-sitter-analyzer.uv.lock`
- `internal/farmserve/buildstore.go` -> `lymnet/farmserve/buildstore.go`
- `internal/farmserve/buildstore_test.go` -> `lymnet/farmserve/buildstore_test.go`
- `internal/farmserve/cloexec_unix.go` -> `lymnet/farmserve/cloexec_unix.go`
- `internal/farmserve/cloexec_windows.go` -> `lymnet/farmserve/cloexec_windows.go`
- `internal/farmserve/connection.go` -> `lymnet/farmserve/connection.go`
- `internal/farmserve/connection_test.go` -> `lymnet/farmserve/connection_test.go`
- `internal/farmserve/dependencies.go` -> `lymnet/farmserve/dependencies.go`
- `internal/farmserve/dependencies_test.go` -> `lymnet/farmserve/dependencies_test.go`
- `internal/farmserve/dial.go` -> `lymnet/farmserve/dial.go`
- `internal/farmserve/doc.go` -> `lymnet/farmserve/doc.go`
- `internal/farmserve/dotnet.go` -> `lymnet/farmserve/dotnet.go`
- `internal/farmserve/entry.go` -> `lymnet/farmserve/entry.go`
- `internal/farmserve/entry_integration_linux_test.go` -> `lymnet/farmserve/entry_integration_linux_test.go`
- `internal/farmserve/export_linux_test.go` -> `lymnet/farmserve/export_linux_test.go`
- `internal/farmserve/export_test.go` -> `lymnet/farmserve/export_test.go`
- `internal/farmserve/fifo_other_test.go` -> `lymnet/farmserve/fifo_other_test.go`
- `internal/farmserve/fifo_unix_test.go` -> `lymnet/farmserve/fifo_unix_test.go`
- `internal/farmserve/fileid_unix.go` -> `lymnet/farmserve/fileid_unix.go`
- `internal/farmserve/fileid_windows.go` -> `lymnet/farmserve/fileid_windows.go`
- `internal/farmserve/findtoolchain_test.go` -> `lymnet/farmserve/findtoolchain_test.go`
- `internal/farmserve/freespace.go` -> `lymnet/farmserve/freespace.go`
- `internal/farmserve/golang.go` -> `lymnet/farmserve/golang.go`
- `internal/farmserve/handoff.go` -> `lymnet/farmserve/handoff.go`
- `internal/farmserve/handoff_integration_linux_test.go` -> `lymnet/farmserve/handoff_integration_linux_test.go`
- `internal/farmserve/identity.go` -> `lymnet/farmserve/identity.go`
- `internal/farmserve/identity_linux.go` -> `lymnet/farmserve/identity_linux.go`
- `internal/farmserve/identity_other.go` -> `lymnet/farmserve/identity_other.go`
- `internal/farmserve/identity_test.go` -> `lymnet/farmserve/identity_test.go`
- `internal/farmserve/installedrelease.go` -> `lymnet/farmserve/installedrelease.go`
- `internal/farmserve/language.go` -> `lymnet/farmserve/language.go`
- `internal/farmserve/language_test.go` -> `lymnet/farmserve/language_test.go`
- `internal/farmserve/launch.go` -> `lymnet/farmserve/launch.go`
- `internal/farmserve/launch_linux.go` -> `lymnet/farmserve/launch_linux.go`
- `internal/farmserve/launch_other.go` -> `lymnet/farmserve/launch_other.go`
- `internal/farmserve/launch_test.go` -> `lymnet/farmserve/launch_test.go`
- `internal/farmserve/link.go` -> `lymnet/farmserve/link.go`
- `internal/farmserve/listenerdial_linux_test.go` -> `lymnet/farmserve/listenerdial_linux_test.go`
- `internal/farmserve/listenersocket_integration_linux_test.go` -> `lymnet/farmserve/listenersocket_integration_linux_test.go`
- `internal/farmserve/modes.go` -> `lymnet/farmserve/modes.go`
- `internal/farmserve/modes_test.go` -> `lymnet/farmserve/modes_test.go`
- `internal/farmserve/modesownuser.go` -> `lymnet/farmserve/modesownuser.go`
- `internal/farmserve/namespace_integration_linux_test.go` -> `lymnet/farmserve/namespace_integration_linux_test.go`
- `internal/farmserve/namespace_linux.go` -> `lymnet/farmserve/namespace_linux.go`
- `internal/farmserve/namespace_linux_test.go` -> `lymnet/farmserve/namespace_linux_test.go`
- `internal/farmserve/namespace_other.go` -> `lymnet/farmserve/namespace_other.go`
- `internal/farmserve/node.go` -> `lymnet/farmserve/node.go`
- `internal/farmserve/nofollow_unix.go` -> `lymnet/farmserve/nofollow_unix.go`
- `internal/farmserve/nofollow_windows.go` -> `lymnet/farmserve/nofollow_windows.go`
- `internal/farmserve/npmlock_integration_test.go` -> `lymnet/farmserve/npmlock_integration_test.go`
- `internal/farmserve/offer.go` -> `lymnet/farmserve/offer.go`
- `internal/farmserve/ownrelease.go` -> `lymnet/farmserve/ownrelease.go`
- `internal/farmserve/ownuser.go` -> `lymnet/farmserve/ownuser.go`
- `internal/farmserve/ownuser_integration_linux_test.go` -> `lymnet/farmserve/ownuser_integration_linux_test.go`
- `internal/farmserve/ownuser_linux.go` -> `lymnet/farmserve/ownuser_linux.go`
- `internal/farmserve/ownuser_other.go` -> `lymnet/farmserve/ownuser_other.go`
- `internal/farmserve/pairings.go` -> `lymnet/farmserve/pairings.go`
- `internal/farmserve/peerroot.go` -> `lymnet/farmserve/peerroot.go`
- `internal/farmserve/peerruns.go` -> `lymnet/farmserve/peerruns.go`
- `internal/farmserve/peerruns_test.go` -> `lymnet/farmserve/peerruns_test.go`
- `internal/farmserve/peers.go` -> `lymnet/farmserve/peers.go`
- `internal/farmserve/probe.go` -> `lymnet/farmserve/probe.go`
- `internal/farmserve/probe_integration_linux_test.go` -> `lymnet/farmserve/probe_integration_linux_test.go`
- `internal/farmserve/probe_test.go` -> `lymnet/farmserve/probe_test.go`
- `internal/farmserve/provision.go` -> `lymnet/farmserve/provision.go`
- `internal/farmserve/provision_integration_linux_test.go` -> `lymnet/farmserve/provision_integration_linux_test.go`
- `internal/farmserve/provision_test.go` -> `lymnet/farmserve/provision_test.go`
- `internal/farmserve/prune.go` -> `lymnet/farmserve/prune.go`
- `internal/farmserve/push.go` -> `lymnet/farmserve/push.go`
- `internal/farmserve/python.go` -> `lymnet/farmserve/python.go`
- `internal/farmserve/ramroot.go` -> `lymnet/farmserve/ramroot.go`
- `internal/farmserve/ramroot_integration_linux_test.go` -> `lymnet/farmserve/ramroot_integration_linux_test.go`
- `internal/farmserve/ramroot_linux.go` -> `lymnet/farmserve/ramroot_linux.go`
- `internal/farmserve/ramroot_other.go` -> `lymnet/farmserve/ramroot_other.go`
- `internal/farmserve/ramroot_test.go` -> `lymnet/farmserve/ramroot_test.go`
- `internal/farmserve/release.go` -> `lymnet/farmserve/release.go`
- `internal/farmserve/release_test.go` -> `lymnet/farmserve/release_test.go`
- `internal/farmserve/restart_linux.go` -> `lymnet/farmserve/restart_linux.go`
- `internal/farmserve/restart_other.go` -> `lymnet/farmserve/restart_other.go`
- `internal/farmserve/results_test.go` -> `lymnet/farmserve/results_test.go`
- `internal/farmserve/runner.go` -> `lymnet/farmserve/runner.go`
- `internal/farmserve/runner_integration_linux_test.go` -> `lymnet/farmserve/runner_integration_linux_test.go`
- `internal/farmserve/runsession.go` -> `lymnet/farmserve/runsession.go`
- `internal/farmserve/runsession_integration_linux_test.go` -> `lymnet/farmserve/runsession_integration_linux_test.go`
- `internal/farmserve/runslot.go` -> `lymnet/farmserve/runslot.go`
- `internal/farmserve/rust.go` -> `lymnet/farmserve/rust.go`
- `internal/farmserve/rust_test.go` -> `lymnet/farmserve/rust_test.go`
- `internal/farmserve/sandbox_filter_linux.go` -> `lymnet/farmserve/sandbox_filter_linux.go`
- `internal/farmserve/sandbox_linux.go` -> `lymnet/farmserve/sandbox_linux.go`
- `internal/farmserve/sandbox_linux_amd64.go` -> `lymnet/farmserve/sandbox_linux_amd64.go`
- `internal/farmserve/sandbox_linux_arm64.go` -> `lymnet/farmserve/sandbox_linux_arm64.go`
- `internal/farmserve/sandbox_linux_other.go` -> `lymnet/farmserve/sandbox_linux_other.go`
- `internal/farmserve/scheduler.go` -> `lymnet/farmserve/scheduler.go`
- `internal/farmserve/scheduler_test.go` -> `lymnet/farmserve/scheduler_test.go`
- `internal/farmserve/serve.go` -> `lymnet/farmserve/serve.go`
- `internal/farmserve/serve_test.go` -> `lymnet/farmserve/serve_test.go`
- `internal/farmserve/spool.go` -> `lymnet/farmserve/spool.go`
- `internal/farmserve/starthost_test.go` -> `lymnet/farmserve/starthost_test.go`
- `internal/farmserve/testmain_test.go` -> `lymnet/farmserve/testmain_test.go`
- `internal/farmserve/toolchainmode_linux_test.go` -> `lymnet/farmserve/toolchainmode_linux_test.go`
- `internal/farmserve/toolchainstore_test.go` -> `lymnet/farmserve/toolchainstore_test.go`
- `internal/farmserve/toolfloors.go` -> `lymnet/farmserve/toolfloors.go`
- `internal/farmserve/treestore.go` -> `lymnet/farmserve/treestore.go`
- `internal/farmserve/treestore_integration_test.go` -> `lymnet/farmserve/treestore_integration_test.go`
- `internal/farmserve/trim.go` -> `lymnet/farmserve/trim.go`
- `internal/farmserve/trim_test.go` -> `lymnet/farmserve/trim_test.go`
- `internal/farmserve/unpack.go` -> `lymnet/farmserve/unpack.go`
- `internal/farmserve/unpack_test.go` -> `lymnet/farmserve/unpack_test.go`
- `internal/farmserve/update.go` -> `lymnet/farmserve/update.go`
- `internal/farmserve/update_integration_linux_test.go` -> `lymnet/farmserve/update_integration_linux_test.go`
- `internal/farmserve/update_test.go` -> `lymnet/farmserve/update_test.go`
- `internal/farmserve/testdata/dpkg/neve-status#` -> `lymnet/farmserve/testdata/dpkg/neve-status#`
- `internal/farmserve/testdata/dpkg/sources.yaml` -> `lymnet/farmserve/testdata/dpkg/sources.yaml`
- `internal/farmserve/testdata/seccompprobe/main.go` -> `lymnet/farmserve/testdata/seccompprobe/main.go`
- `internal/farmserve/testdata/probes/neve-mounts#` -> `lymnet/testkit/farmkit/probes/neve-mounts#`
- `internal/farmserve/testdata/probes/neve-swaps#` -> `lymnet/testkit/farmkit/probes/neve-swaps#`
- `internal/farmserve/testdata/probes/septim-mounts#` -> `lymnet/testkit/farmkit/probes/septim-mounts#`
- `internal/farmserve/testdata/probes/septim-wsl.conf` -> `lymnet/testkit/farmkit/probes/septim-wsl.conf`
- `internal/farmserve/testdata/probes/sources.yaml` -> `lymnet/testkit/farmkit/probes/sources.yaml`
- `internal/testkit/farmkit/export_test.go` -> `lymnet/testkit/farmkit/export_test.go`
- `internal/testkit/farmkit/farmend.go` -> `lymnet/testkit/farmkit/farmend.go`
- `internal/testkit/farmkit/farmkit.go` -> `lymnet/testkit/farmkit/farmkit.go`
- `internal/testkit/farmkit/peers.go` -> `lymnet/testkit/farmkit/peers.go`
- `internal/testkit/farmkit/probes.go` -> `lymnet/testkit/farmkit/probes.go`
- `internal/testkit/farmkit/receive.go` -> `lymnet/testkit/farmkit/receive.go`
- `internal/testkit/farmkit/receive_test.go` -> `lymnet/testkit/farmkit/receive_test.go`
- `internal/testkit/farmkit/testmain_test.go` -> `lymnet/testkit/farmkit/testmain_test.go`

**Create:**
- `lymnet/farmcaller/doc.go`
- `lymnet/farmcaller/testmain_test.go`
- `lymnet/farmcaller/modules.go`

**Edit:**
- `lymnet/go.mod`
- `lymnet/go.sum`
- `cmd/lym/farm.go`
- `cmd/lym/farmwatch.go`
- `internal/gateslot/farmfacts.go`
- `internal/gateslot/doc.go`
- `internal/gatecli/farm.go`
- `internal/gatecli/farmattempt.go`
- `internal/gatecli/farmchoice.go`
- `internal/gatecli/farmresults.go`
- `internal/gatecli/farmroute.go`
- `internal/gatecli/farmssh.go`
- `internal/gatecli/farmthrottle.go`
- `internal/gatecli/pair.go`
- `internal/hubview/farm.go`
- `internal/hubview/gateruns.go`
- `internal/hubview/hub.go`
- `internal/viewcli/farm.go`
- `internal/machinecli/farmserver.go`
- `tools/deploy/release.go`
- `internal/testkit/lymbin/lymbin.go`
- `cmd/lym#allowedNetworkEncoders`
- `cmd/lym#testOnlyCodeAllowed`
- `cmd/lym#unboundedWaitFiles`
- `plan:cmd/lym#TestFarmRunRoute`
- `internal/langtable_test#literalExemptions`
- `internal/testkit#moduleTestkitImporter`
- `internal/testkit#testkitFindings`
- `internal/testkit#TestTestkitFindings`
- `internal/testkit/doc.go`
- `pattern/PATTERN-gate-farm.md`
- `pattern/PATTERN-daemon-wakeups.md`
- `pattern/PATTERN-language-table.md`
- `pattern/PATTERN-sole-parsers.md`
- `pattern/PATTERN-lym-release.md`
- `pattern/PATTERN-test-isolation.md`
- `docs/overview.md`
- `docs/languages.md`
- `internal/gocmdenv/doc.go`
- `internal/gocmdenv#LocalReadOnly`
- `internal/gocmdenv_test#TestPins`

**Delete:**
- `internal/gocmdenv#Local`
- `internal/gocmdenv#pinned`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/hubview/doc.go`
- `internal/viewcli/doc.go`
- `internal/machinecli/doc.go`
- `tools/deploy/doc.go`
- `internal/impactset#NestedModules`

**After:**
- `2-spawn-lifecycle`
- `3-shared-file-locks`
- `4-store-git`
- `5-module-log`
- `6-farm-names`
- `8-farmwire-move`
- `9-link-channels`
- `15-tests-onto-the-starter`

**Intent:** Move the listener, the farm server and their kit into the module with `git mv`, and swap lym's base packages for the module's.
The packages' decisions were cut loose in place before, so the diff of each file is its import block, its qualifiers and the sites named below.

The packages and their layers:

- `lymnet/farmlisten`, network layer: the transport and link half, the gate calls' socket, the state record and the lease client.
- `lymnet/farmcaller`, farm layer: the toolchain, dependency and lock-file provisioning of the calling machine.
  Its `doc.go` takes over the passages of the listener's package comment on the toolchains and on how each worktree names its dependencies; the listener's keeps the rest.
- `lymnet/farmserve`, farm layer: the server, scheduler, runner, sandbox and modes.
- `lymnet/testkit/farmkit`: the kit, whose probe recordings it now embeds and writes into the test's own directory, since no module test may read by a path from lym's root.

The lease client, `RequestFarmLease`, `FarmLease`, `FarmRefusal` and `FarmResultsReceiver`, goes with the listener whose socket it speaks to.
Were it to stay in `internal/gateslot`, the module's tests would need a stand-in for it beside the three the record names.
`PATTERN-gate-farm.md`'s line that `internal/gateslot` holds the lease and talks to the listener says instead that `lymnet/farmlisten` holds that client,
and that `gateslot` weighs the farm's queue reports for the hub's slots.
`gateslot` keeps the pool, the chooser and the config, and `FarmRunEnvNames` moves to its `farmfacts.go`.
The client's errors open with `farmlisten:` in place of `gateslot:`; `grep -rn 'gateslot: .*farm' --include=*.go .` names the tests that assert the old text, and their literals change with it.

Base packages, per site:

| lym | module |
|---|---|
| `logger` | `netlog`, `SetOutput` included |
| `lymdirs` | `netdirs` |
| `lock` | `internal/filelock`: `Acquire`, `TryAcquire`, `AcquireShared`, `TryAcquireShared`, `AcquireWithin`, `ProbeGrace` |
| `state` | `internal/records`: `ReadJSON`, `WriteJSON` |
| `fsx.AtomicWriteBytes` | `internal/records.WriteFile` with mode 0600 for the pid file and the tree list, the mode both files have today |
| `fswatch` | `internal/watch` |
| `fslink.CreateDirLink`, `fslink.CreateFileLink` | `internal/links.Create` |
| `fslink.IsLink` | an `os.Lstat` check for `os.ModeSymlink` in `trim_test.go` |
| `lymtemp.MkdirTemp`, `os.MkdirTemp` | `internal/tempdir.Make`, under the directory each site names already, or under the handed-in temp directory |
| `gitrepo`, `gitexec.VersionLine` | `internal/gitstore` |
| `proc` and `exec.Command`, `exec.CommandContext` | `spawn`, whose `Start`, `Wait`, `Run` and `Output` log in place of the sites' own start and end lines |
| `gocmdenv.Local` | an unexported function of `farmcaller` beside its two callers |
| `impactset.NestedModules` | `farmcaller/modules.go`, over `golang.org/x/mod/modfile` |
| `tiergate`, `tmuxkit`, `gitkit`, `permkit`, `scankit` | `testkit/tiercheck`, `testkit/testmain`, `gitstore.Run` in tier1 tests, and a local chmod with its cleanup |

`treestore_integration_test.go` makes its packs with `rev-list` and `pack-objects` through `gitstore.Run`, and asks `cat-file` which trees the source holds, in place of `gitrepo`'s `TreePack` and `PresentTrees`.
`testmain_test.go` of each package calls `testmain.Main`, after its helper roles.
`lymnet/farmcaller/testmain_test.go` is untagged support.

The root `gocmdenv.Local` goes with its last callers, as `PATTERN-test-only-code` asks.
`pinned` then has one caller, which always asks for both pins, so its body moves into `LocalReadOnly` and its `readOnly` parameter goes.
The package comment and `LocalReadOnly`'s doc comment state the `GOTOOLCHAIN=local` pin without naming `Local`.
`TestPins` drops the row `Local_SetsTheToolchainLast`,
since `LocalReadOnly_AppendsToTheLastGoFlagsValue` already wants that entry last where the env holds none.
The row `Local_ReplacesEveryToolchainEntryAndKeepsGoFlags` becomes a `LocalReadOnly` row with the same env,
`GOTOOLCHAIN=auto`, `GOFLAGS=-mod=mod`, `GOTOOLCHAIN=go1.99.0`,
wanting `GOFLAGS=-mod=mod -mod=readonly` then `GOTOOLCHAIN=local`.

`lymnet/go.mod` requires `golang.org/x/sys` directly and `golang.org/x/mod`, at the root's versions, and nothing else new.

Guards and lists follow the files:

- `allowedNetworkEncoders` admits `farmlisten/repin.go`, `farmserve/entry.go`, `farmserve/runsession.go` and `farmserve/peerruns.go`.
  The first three encode onto a socket or a pipe and write an unrelated file, and the last writes a status record derived whole at every change, which holds no key to keep.
- `testOnlyCodeAllowed` loses the `watch` and `gitstore` entries, whose callers are written now.
- `unboundedWaitFiles` and `literalExemptions` take the new paths, the latter with `lymnet/farmcaller` for the three dependency files and a new entry for `lymnet/farmcaller/modules.go`, the `go.mod` read of the go-sum dependency kind.
- `TestFarmRunRoute`'s allowed list names `cmd/lym/`, `internal/gatecli/`, `internal/gateslot/`, `lymnet/farmlang/`, `lymnet/farmjob/`, `lymnet/farmlisten/`, `lymnet/farmcaller/`,
  `lymnet/farmserve/`, `lymnet/testkit/farmkit/` and `lymnet/testkit/farmstart/`.
- The testkit scan's exemption for `internal/testkit/farmkit/` ends with the kit's move: `moduleTestkitImporter`, its use and its row go.
- `lymbin`'s package comment says that the module's tests start their farm through `lymnet/testkit/farmstart`, and that `StartFarm` serves lym's own.

Every importer outside the moved packages changes its import path, and takes `farmcaller` for the toolchain and dependency calls and `farmlisten` for the lease client.
`grep -rlE '"github.com/Knatte18/loomyard/internal/(farmlisten|farmserve|testkit/farmkit)"' --include=*.go .` lists them.
The production ones are the files above.
In the test files of `internal/gatecli`, `internal/gateslot`, `internal/hubview`, `internal/viewcli`, `internal/farmlive`, `cmd/lym` and `tools/deploy` the imports and qualifiers alone change,
so no target names them, since `edit-test-file` admits no test file.

The pattern backgrounds and the two docs name the packages' and tests' new places; `grep -rn 'internal/farm\(serve\|listen\|wire\)\|testkit/farmkit' pattern docs/*.md PATTERN.md` finds each, and afterwards finds `internal/farmlive` alone.

The moved tests keep their tiers and cases, so a tier0 run grows by nothing.

**ImpactSummary:** Three packages change module; the eleven root packages that use them change import paths, and no wire format, record, path on disk or command line changes.
