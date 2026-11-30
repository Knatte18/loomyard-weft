# Card 5 — farmserve-ram-root

**Create:**
- `plan:internal/lymdirs#FarmRAMRootSize` -> `const FarmRAMRootSize = "16g"`
- `plan:internal/lymdirs#FarmRunTreeName` -> `const FarmRunTreeName = "tree"`
- `plan:internal/lymdirs#FarmRunPoolName` -> `const FarmRunPoolName = "pool"`
- `plan:internal/lymdirs#FarmRunHomeName` -> `const FarmRunHomeName = "home"`
- `plan:internal/lymdirs#FarmRunTmpName` -> `const FarmRunTmpName = "tmp"`
- `plan:internal/lymdirs#FarmPrebuiltDirName` -> `const FarmPrebuiltDirName = "prebuilt"`
- `plan:internal/farmserve#ramRoot` -> `type ramRoot struct`
- `plan:internal/farmserve#openRAMRoot` -> `func openRAMRoot(dir, size string) (*ramRoot, error)`
- `plan:internal/farmserve#ramRoot.sweep` -> `func (r *ramRoot) sweep() error`
- `plan:internal/farmserve#ramRoot.freeMB` -> `func (r *ramRoot) freeMB() (int64, error)`
- `plan:internal/farmserve#runDir` -> `type runDir struct`
- `plan:internal/farmserve#ramRoot.newRun` -> `func (r *ramRoot) newRun() (runDir, error)`
- `plan:internal/farmserve#runDir.remove` -> `func (d runDir) remove() error`
- `internal/farmserve/ramroot_integration_linux_test.go`

**Edit:**
- `internal/lymdirs#FarmRAMRootDir`
- `internal/farmserve#Options`
- `internal/farmserve#Run`
- `cmd/lymfarm#main`
- `cmd/lymfarm#serve`

**Extends:**
- `internal/lymdirs/doc.go`
- `internal/farmserve/doc.go`

**Uses:**
- `internal/testkit/lymbin#BuildFarm`
- `internal/testkit/lymbin#InstallFarm`
- `internal/testkit/lymbin#StartFarm`

**Intent:**
D10's RAM root: `FarmRAMRootDir` becomes `/srv/lf`, and `FarmRAMRootSize` is `16g`; both are named only in `internal/lymdirs` (`PATTERN-lym-files`).
The run directory's siblings are `FarmRunTreeName`, `FarmRunPoolName`, `FarmRunHomeName` and `FarmRunTmpName`, and `FarmPrebuiltDirName` is the directory in the RAM root that keeps prebuilt `lym` binaries by content hash (D12).
No code reads `FarmRAMRootDir` today, so the value change moves nothing.

`openRAMRoot` creates `dir`, then reads whether a tmpfs is mounted at it through `statfs` (the tmpfs magic number, one named constant).
None mounted: it mounts a tmpfs with `size=<size>`.
One mounted, left by a killed server or a server before a re-exec: it remounts it with `MS_REMOUNT` and the size, never a second tmpfs over it; a remount the kernel refuses because the root holds more than the size is logged at Warn and the start goes on with the old size.
`sweep` removes every entry of the root but `FarmPrebuiltDirName`, the leftovers of a killed server.
`freeMB` returns the root's free space in MB from `statfs`.
`newRun` makes a run directory of four random lower-case letters or digits under the root, retrying a taken name, with its `tree`, `pool`, `home` and `tmp` children; `remove` deletes it whole.
A uid of up to five digits keeps `/srv/lf/<run>/tmp/lym-<uid>/r<4>` at 32 characters, under D10's socket path budget.

`Options` gains `RAMRoot`, the directory the server mounts at, and `RAMRootSize`.
`Run` calls `openRAMRoot` and then `sweep` once it holds its lock (D2), before it reads the pairing.
An empty `RAMRoot` mounts nothing, as an in-process test's options leave it.
A root that cannot be created or mounted does not stop the start: `Run` logs it at Warn with the way forward, start the farm from its shortcut, which runs the server as root, and serves on with no RAM root, so card 7's scheduler refuses every lease naming the root and each call runs locally (D17).
So the existing `farmserve` `TestRun` rows, which leave `RAMRoot` empty, and the tier1 tests that start `lymfarm serve` unprivileged without `-test-root`, which fail the mount, still connect as today.

`cmd/lymfarm`'s serve mode passes `lymdirs.FarmRAMRootDir` and `lymdirs.FarmRAMRootSize`, unless the hidden flag `-test-root <dir>` is given: it selects the test-only non-root mode of the Constraints, putting the RAM root at `<dir>/ram`, and only beside it the hidden flag `-test-size <size>` replaces the size.
The flags relocate and size the root only; the start script never passes them, and in a non-root start `mount` succeeds only inside the unprivileged user and mount namespace a test starts the server in.
Later parts' run-user creation and uid drop are skipped in that mode; this card has neither, so the mode only relocates the root.
The package comment of `cmd/lymfarm` names the two flags.

`ramroot_integration_linux_test.go` is tier1, in package `farmserve_test`.
It starts `sh` through `lymbin.StartFarm`, so the shell and every server share one user and mount namespace.
The shell starts the installed server with `-test-root` and a stored pairing whose one candidate refuses dials, waits for its pid file, writes a leftover run directory and a 2 MB file into the root, kills the server with SIGKILL, and starts a second one, then a third with `-test-size 1m` after killing the second, waiting for each pid file; it prints the lines of `/proc/self/mountinfo` for the root and the root's entries after each start, and the third server's stderr.
The test checks that exactly one tmpfs mount line names the root after the second and third starts, so each later server remounted the first one's tmpfs instead of stacking another; that the leftover directory is gone after the second start, so the sweep ran; and that the third start, whose remount below the root's use the kernel refuses, logged the refused remount and still wrote its pid file.
The run directory's life is covered by card 7's run session test and card 12's tier1 tests.

**ImpactSummary:** `farmserve.Run` now mounts and sweeps its RAM root before reading the pairing and serves on without one when the mount fails; `cmd/lymfarm`'s serve gains two hidden flags; no caller outside the farm server reads the changed constant.
