# Card 14 — lymrelease-move

**Rename:**
- `internal/lymrelease/decide.go` -> `lymnet/lymrelease/decide.go`
- `internal/lymrelease/dirs.go` -> `lymnet/lymrelease/dirs.go`
- `internal/lymrelease/doc.go` -> `lymnet/lymrelease/doc.go`
- `internal/lymrelease/holds.go` -> `lymnet/lymrelease/holds.go`
- `internal/lymrelease/holds_test.go` -> `lymnet/lymrelease/holds_test.go`
- `internal/lymrelease/install.go` -> `lymnet/lymrelease/install.go`
- `internal/lymrelease/install_test.go` -> `lymnet/lymrelease/install_test.go`
- `internal/lymrelease/installed.go` -> `lymnet/lymrelease/installed.go`
- `internal/lymrelease/key.go` -> `lymnet/lymrelease/key.go`
- `internal/lymrelease/manifest.go` -> `lymnet/lymrelease/manifest.go`
- `internal/lymrelease/manifest_test.go` -> `lymnet/lymrelease/manifest_test.go`
- `internal/lymrelease/mirror.go` -> `lymnet/lymrelease/mirror.go`
- `internal/lymrelease/mirror_test.go` -> `lymnet/lymrelease/mirror_test.go`
- `internal/lymrelease/pin.go` -> `lymnet/lymrelease/pin.go`
- `internal/lymrelease/plugintar.go` -> `lymnet/lymrelease/plugintar.go`
- `internal/lymrelease/probe.go` -> `lymnet/lymrelease/probe.go`
- `internal/lymrelease/release.go` -> `lymnet/lymrelease/release.go`
- `internal/lymrelease/release_test.go` -> `lymnet/lymrelease/release_test.go`
- `internal/lymrelease/runprobe.go` -> `lymnet/lymrelease/runprobe.go`
- `internal/lymrelease/testmain_test.go` -> `lymnet/lymrelease/testmain_test.go`
- `internal/lymrelease/tree.go` -> `lymnet/lymrelease/tree.go`
- `internal/lymrelease/tree_test.go` -> `lymnet/lymrelease/tree_test.go`
- `internal/lymrelease/trust.go` -> `lymnet/lymrelease/trust.go`
- `internal/lymrelease/trust_test.go` -> `lymnet/lymrelease/trust_test.go`
- `internal/testkit/releasekit/doc.go` -> `lymnet/testkit/netkit/doc.go`
- `internal/testkit/releasekit/releasekit.go` -> `lymnet/testkit/netkit/releases.go`
- `internal/testkit/releasekit/installed_plugins.json` -> `lymnet/testkit/netkit/installed_plugins.json`

**Edit:**
- `internal/farmlisten#`
- `internal/farmserve#`
- `internal/gatecli#`
- `internal/machinecli#`
- `internal/peercli#`
- `internal/peerengine#`
- `internal/quarrycli#`
- `internal/testkit/farmkit#`
- `tools/deploy#`
- `cmd/lym#farmOwnUserOptions`
- `plan:internal/netstate#ReleaseDirs`
- `internal/fslink_test#allowedLinkCalls`
- `docs/overview.md`
- `pattern/PATTERN-cli-cobra.md`
- `pattern/PATTERN-lym-files.md`

**After:**
- `5-module-records`
- `6-module-spawn`
- `7-module-links`
- `10-module-names`
- `11-state-handed-in`
- `12-contract-test-home`

**Intent:** Move the release package and its test kit into the module with `git mv`, onto the module's own owners.

In `lymnet/lymrelease`:

- `lymdirs` names become `netdirs` names, and `lock` calls become `filelock` calls.
- `state.ReadJSON` and `state.WriteJSON` become `records`' functions with the same record and lock paths.
- `fsx.AtomicWriteBytes` becomes `records.WriteFile` with mode 0600, the mode the files have now.
- `installParts` makes its extraction directory through `tempdir.Make` under `Machine.TempDir`'s directory.
- `copyEntry` copies a link through `links.Copy`, so the entry for `mirror.go` leaves the fslink scan's allowlist.
  `ExtractPluginTar` keeps `os.Root.Symlink`, which confines the link to its root and which that scan does not count.
- `RunProbe` builds its command with `spawn.Command`, sets its output and wait delay as now, runs it with `spawn.Run`,
  and tells a busy executable with `spawn.IsBusy`.

The streaming writes beside their destination, `stageBinary` and `writePluginTar`, keep `os.CreateTemp` in that named directory.
No API changes.

The kit becomes package `netkit`, the module's plain test-support package.
All of it moves, since its imports are the release package and the names alone;
its doc comment takes the new name and keeps the recording's source.
The module's tests use `tiercheck` and `testmain`.
`TestHolds` mirrors a plugin holding a symbolic link and compares the tree hash, which covers the link's raw text, so it holds the change to `links.Copy`.

In the listed lym packages only import lines and the `releasekit` qualifier change, and the two comments that name the old paths:
`internal/machinecli/doc.go`'s and the header of `internal/farmlisten/update_test.go`.
`grep -rnE 'internal/lymrelease|releasekit' --include=*.go --include=*.md .` finds every place; afterwards it finds only `docs/research`.
`docs/overview.md`, `pattern/PATTERN-cli-cobra.md` and the links section of `pattern/PATTERN-lym-files.md` take the new path,
and that section says the mirror copies a link through the module's `links`.

The existing tests cover the rest; they keep their tiers and add no time.

**ImpactSummary:** Import lines across eleven lym packages and the probe's log lines, reworded to name the process; file formats, paths and modes are unchanged.
