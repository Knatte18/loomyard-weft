---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
  - id: F4
    status: resolved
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
    answer: "Settled by the added entry titled `Added after Discussion (parent, 2026-11-30): A nested gate call on the farm runs unslotted`."
  - id: F16
    status: open
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
findings:
  - id: F22
    carries: F3
    severity: BLOCKING
    class: design
    location: _lym/plan/07-farmserve-runs.md:66
    summary: "The run's processes are still left alive when its directory is removed and its slots freed: card 7 kills by group and env entry only on cancel, overdue and lost connection, never after a runner that crashed or exited by itself (D10, D12 name that case), and card 6's prebuild env carries no runEnvKey entry, so no kill reaches the prebuild's own process group"
    fix: "Card 7: after the runner exits for any reason, run the same kill (the runner's process group, then every process carrying the run's `runEnvKey` entry) before the run directory is removed and the slots released, set a `WaitDelay` on the runner's `exec.Cmd` so a process that escaped and holds its stdout cannot hang the wait, and add a `runSession` row with a script runner that starts a marked `sleep` in a process group of its own and then dies by SIGKILL, checking the sleep is gone and the slot released. Card 6: add `runEnvKey` to the prebuild's env, and mark file descriptor 3 close-on-exec before any command starts, since a descriptor inherited through `ExtraFiles` otherwise passes to every command and its leftovers. Unverified: that the new row fails once the exit-path kill is removed."
  - id: F23
    severity: BLOCKING
    class: design
    location: _lym/plan/07-farmserve-runs.md:56
    summary: "A run that ends before its runner starts has no stated end: the spool reader waits until more data or `FrameRunEnd`, the cancel text only closes the runner's stdin, a granted run cancelled with no `FrameRunStart` leaves the run directory made at grant, and card 12's `fallback` path never releases the lease, so a failed tree send can hold a farm slot for the rest of the call or for good"
    fix: "Card 7: a `FrameRunCancel` or a lost connection ends the spool wait and the unpack, then removes the run directory, unregisters the run and releases its slots; a granted run with no `FrameRunStart` that is cancelled or loses its connection has its run directory removed too; add a `runSession` row cancelling a run whose tree stream never ends. Card 8: `runRelay.start` sends `FrameRunCancel` when its `tree` function fails. Card 12: `runFarm` releases the farm lease on every `fallback` and on a `farmRunRequest` local reason, before the local run starts, and the `farmTree` `Write` failure row checks the release. State in card 9's drain bound what bounds a granted run whose upload stalls, or drop the claim that the farm's deadline bounds it, since that deadline starts with the runner."
  - id: F24
    severity: BLOCKING
    class: design
    location: _lym/plan/06-lymfarm-runner-mode.md:39
    summary: "Commands resolve `go` on the runner's PATH, and card 6 line 50 says a farm without Go fails the prebuild and gives no verdict, but a run with no prebuild runs `go test` straight, exits 127 and is recorded as a failed tier, a false red (D17)"
    fix: "Card 6: before it prebuilds or runs any command, the runner looks `go` up on its own PATH and, when it is absent, writes a result whose refusal names that, so the run is no verdict whether or not it prebuilds. Rewrite the line 50 claim to match, and add a runner row whose PATH holds no `go`, with a request asking no prebuild, expecting the refusal and no command run. Every request that reaches the farm is `go-json` (card 12), so the lookup needs no counter test."
  - id: F25
    severity: BLOCKING
    class: design
    location: _lym/plan/12-gatecli-farm-routing.md:74
    summary: "The active farm run this row needs, like every farm tier1 row of cards 5, 12 and 13, cannot exist: `lymbin.StartFarm` maps the test's non-zero uid with no ambient capability, so the server cannot mount, and card 5 detects a mounted tmpfs through statfs, which also matches a plain directory on a tmpfs /tmp"
    fix: "Two changes on card 5. (1) Move `internal/testkit/lymbin#StartFarm` from Uses to Edit and give its `SysProcAttr` `AmbientCaps` holding `CAP_SYS_ADMIN`, so the exec'd shell and server keep the right to mount in their namespace; the overlay with that move passed `lym loom validate-plan --overlay` with no new blocking finding. (2) `openRAMRoot` reads whether a tmpfs is mounted at `dir` from `/proc/self/mountinfo` (a mount point equal to `dir` with type tmpfs), not from the statfs magic, which reports the filesystem holding `dir`; keep statfs for `freeMB` only. Unverified: that the ambient capability suffices for the mount and for card 6's later namespaces under Go's start path; the kernel rule was probed with `unshare`, not with a Go test."
  - id: F26
    severity: BLOCKING
    class: consistency
    location: _lym/plan/05-farmserve-ram-root.md:46
    summary: "The tier1 row's third start can never see its remount refused: the 2 MB file is written before the second start, whose sweep removes every entry but the prebuilt and cache directories, so the root is empty when it is remounted at 1m; the wait for each later pid file is also met by the killed server's stale file"
    fix: "In card 5's test paragraph, write the 2 MB file under the root's `lymdirs.FarmGoCacheDirName` directory, which the sweep keeps, and have the shell wait until the pid file holds the new server's `$!`. State in the Intent that `Run` writes the pid file only after `openRAMRoot` and `sweep`, or have the shell wait on another sign that both are done. Unverified: that the row fails once the refused-remount handling is broken."
  - id: F27
    severity: BLOCKING
    class: consistency
    location: _lym/plan/09-farm-lease-socket.md:74
    summary: "No `TestSocket` row that needs a farm can run: line 64 gives the listener a `Timing` whose `After` fires at once, and that same `After` bounds the handshake and every read's silence (`internal/farmwire/conn.go` exchange, `heartbeat.go` readWithinSilence), so the farm connection is closed as silent"
    fix: "Card 9: give `farmlisten.Options` its own wait function for the drain loop (for example `DrainAfter`, nil meaning `time.After`) instead of reading `Timing.After`; `TestSocket` keeps `farmwire.DefaultTiming()` for the connection and shortens only the drain wait. In the same row text, make the short socket directory with `lymtemp.MkdirTemp`, as `internal/creelengine/server_test.go` does, rather than under the system temp root."
  - id: F28
    severity: BLOCKING
    class: consistency
    location: _lym/plan/07-farmserve-runs.md:90
    summary: "The rows asserting a runner ends `within the grace` (lines 89 and 90) compare real time to a 2 s bound a loaded machine can reach, which `PATTERN-test-speed` forbids; line 90's unpack seam is also a field of a `runSession` that `dialer.serve` builds, out of the test's reach"
    fix: "Card 7: line 90 asserts that the second run's runner has exited, with no result, while the first run's unpack is still held, under a generous deadline of a minute, and releases the first afterwards; line 89 gives its request a grace of a minute or more and asserts `run` returns under a generous deadline below it, so only the closed stdin can explain the return. State that the unpack seam sits where the test can set it before `dialer.serve` builds a session, a field of `dialer` or `Options`, both already under Edit."
  - id: F29
    severity: BLOCKING
    class: decision
    location: _lym/plan/12-gatecli-farm-routing.md:34
    summary: "`farmRoute` keeps every tier with `memory_mb` local, but D16 lets every `go-json` tier go and lists what stays local without it, and no added entry licenses the exclusion; it also leaves the memory fields of cards 1, 4 and 11 with no non-zero value ever sent"
    fix: "Choose one. (a) Keep D16: drop the `memory_mb` clause from `farmRoute` and from the `TestFarmRunStaysLocal` row, so such a tier goes to the farm and a cap the farm cannot set returns card 4's refusal and one local rerun. (b) Accept the exclusion until D11: the decision record needs a parent entry adding `memory_mb` tiers to D16's stay-local list, and then cards 1, 4 and 11 drop the memory fields and their rows. The same entry should say whether `--copies` calls, which `farmRoute` also keeps local, are meant to stay."
  - id: F30
    severity: BLOCKING
    class: scope
    location: _lym/plan/03-buildvcs-stamp.md:31
    summary: "The acceptance criterion for D12 that a tier1 test shows the prebuilt binary's build identity carries the caller's revision and modified flag is now carried by no card: card 3 says no test reads it and card 12 dropped it from `TestFarmRunMatchesLocal`"
    fix: "Card 12: let the farm tier1 fixture module declare the module path `github.com/Knatte18/loomyard` and copy the real non-test sources of `internal/buildvcs` into it at test time (they import the standard library only today), with a `cmd/lym` that prints `buildvcs.Running()`'s revision and modified flag; a fixture tier with `prebuilt_lym` and no `{targets}` runs `$LYM_PREBUILT_LYM` on the farm and the test checks the printed identity against the caller's HEAD and dirty state. Drop card 3's sentence that no test reads it. Unverified: that the row fails once the stamp is broken, and that card 3's additions keep the package standard-library only."
  - id: F31
    carries: F16
    severity: MEDIUM
    class: design
    location: _lym/plan/07-farmserve-runs.md:60
    summary: "A stream can still write outside `tree`, against line 60's claim: a `.git/info/exclude` symlink entry (or `.git` itself) passes every unpack check, and `InitEmpty` then runs `git init` and writes the caller's patterns through it, as root"
    fix: "Card 7: `runSession.run` refuses an entry with a path component `.git`, which `git ls-files` never lists, so card 2's real stream is unaffected. Add to the symlink row a tar holding a `.git/info/exclude` symlink to a file outside `tree`, ending with no result and leaving that file unchanged."
---

### [BLOCKING] Processes survive the run directory and the slot release

**Location:** `_lym/plan/07-farmserve-runs.md:66`

**Issue:** The env-entry kill added for F3 runs on cancel, overdue and lost connection only.
A runner that crashes, an OOM kill for example, takes only its command shells with it through Pdeathsig.
`go test` and the test binaries stay in their own groups while line 68's removal and release go on.
D10 and D12 name the runner's crash among the cases that must end the run's processes first.
Card 6 line 43 builds the prebuild's env without `runEnvKey`,
and `PrebuildLym` starts `go build` in a group of its own, so the server's kill misses it too.

### [BLOCKING] No end is stated for a run before its runner starts

**Location:** `_lym/plan/07-farmserve-runs.md:56`

**Issue:** The spool added for F8 makes the unpack wait at its end for more data or `FrameRunEnd`.
Lines 66 to 68 describe a cancel only in terms of a started runner, and no row cancels during the upload.
Line 54 makes the run directory at grant, but only a session removes it.
Card 12 releases the lease after a verdict or a no-verdict attempt, never after `fallback` (lines 46 to 50).
Card 8 sends no cancel when `tree` fails.
D10, D12 and D14 require the slot and the directory to be freed in each of these cases.

### [BLOCKING] A farm without Go reports a red tier

**Location:** `_lym/plan/06-lymfarm-runner-mode.md:39`

**Issue:** Card 6 line 50 rests the no-verdict outcome on the prebuild failing.
A request prebuilds only when `needsPrebuiltLym` says so, and `PrebuildLym` builds nothing for a root without `cmd/lym`.
Otherwise the shell prints `go: not found` and exits 127.
That is no crash signal and no shortage marker (`internal/gatecli/tierrun.go` `runnerCrash`, `failedOnShortage`),
so the caller records a failed tier.
Go's installation is a later part, and the production start is a non-login `wsl` shell,
so this is the expected first state of a farm.

### [BLOCKING] A test farm server never gets a RAM root

**Location:** `_lym/plan/12-gatecli-farm-routing.md:74`

**Issue:** With no RAM root card 7 refuses every lease, so "with a run active" cannot happen.
`StartFarm` (`internal/testkit/lymbin/farm_linux.go`) maps the test's own uid and sets no ambient capability.
A process exec'd that way holds none: `unshare -U -m --map-current-user` showed `CapEff` 0 and a refused tmpfs mount.
Separately, `/tmp` is a tmpfs on this machine, and the test's `-test-root` lies under it.
statfs then reports tmpfs for the not yet mounted `<dir>/ram`, so card 5 remounts a directory that is no mount point,
which the kernel refuses (probed in an `unshare -Urm` namespace).

### [BLOCKING] The refused-remount row sweeps away its own setup

**Location:** `_lym/plan/05-farmserve-ram-root.md:46`

**Issue:** The test paragraph writes the 2 MB file after the first start only.
The second start's sweep deletes it, so the third start remounts an empty root at 1m and succeeds.
The killed server also leaves its pid file, so "waiting for each pid file" returns at once for the later starts.

### [BLOCKING] TestSocket's timing closes its own farm connection

**Location:** `_lym/plan/09-farm-lease-socket.md:74`

**Issue:** The drain row and the `ActiveRuns` row need a granted run over a connected farm.
`farmwire.Timing.After` is the silence bound of the handshake and of every `Receive`.
A fake that fires at once expires both before any byte arrives.

### [BLOCKING] Two rows assert a real-time bound

**Location:** `_lym/plan/07-farmserve-runs.md:90`

**Issue:** `PATTERN-test-speed` says no test compares a measured real time to a bound a loaded machine can reach.
A runner that ended on its closed stdin and one killed after the grace both give no result,
so only the clock tells "within the grace" apart.
The new row also needs to set the unpack seam on a session that `dialer.serve` creates.

### [BLOCKING] Memory-capped tiers are excluded against D16

**Location:** `_lym/plan/12-gatecli-farm-routing.md:34`

**Issue:** D16 says every `go-json` tier may go to the farm and nothing else does,
and names `vstest`, `shared_build`, inherited slots and non-tier holders as staying local.
The exclusion came in with the F9 fix.
The template's `gate.tiers` offers `memory_mb`, so a hub can have every tier held back by it.

### [BLOCKING] The build-identity acceptance criterion lost its test

**Location:** `_lym/plan/03-buildvcs-stamp.md:31`

**Issue:** The decision record's D12 criterion asks a tier1 test to show the identity on the prebuilt binary.
The F11 fix replaced it with three separate links, none of which runs `StampFlags`' own output through a build.
Build info cannot show a `-ldflags` stamp, but running the stamped binary can.

### [MEDIUM] The tar stream can still write outside the tree

**Location:** `_lym/plan/07-farmserve-runs.md:60`

**Issue:** The new refusals cover parents that are symlinks and entries that already exist.
A symlink at `.git/info/exclude` is neither, and the write that follows it comes from `InitEmpty`, not from the unpack.

## Focus verdicts

- **Environment (cards 6, 7, 11):** a command gets the run's `home` as `HOME`, the runner's `PATH`,
  the RAM root's `gocache` and `gomodcache`, the runner's pid as run marker,
  and neither `XDG_RUNTIME_DIR` nor `DBUS_SESSION_BUS_ADDRESS`.
  The caches survive the sweep and the run's removal.
  The process cap holds for commands, and an uncapped command starts in place
  (`internal/proc/memorycap_linux.go` `runScopedPlatform`). The prebuild gap is F22, the `go` lookup F24.
- **Kill path:** F22 and F23. The script-runner row does reach the server's kill before card 6's own timeout could.
- **Receivers and tar:** the plan states no blocking receiver. The write outside the tree is F31.
- **Local against farm:** F29, and the notes below.
- **Drain:** each lease state has a stated client outcome. The unbounded upload phase is in F23's fix.
- **Nested gate:** the plan and the record do not match the code; see the first note below.
- **Test rows:** F25 to F28. The tier0 estimates sum to about 2.6 s, within the 60 s budget.

## Rejected

Observed, but below BLOCKING in an incremental round, so not raised as findings:

- Card 6 line 48 says a nested call runs "from the tree's own gate config".
  A hub's code worktree holds no `_lym/config/gate.yaml` (`_lym` is excluded, and card 11 sends that exclude),
  so `loadGate` returns the `ErrConfigAbsent` refusal and the nested call does not run at all.
  The added entry carries the same premise, which the parent may want to know.
- Card 11 line 44 adds `farmSetup` to the caller's deadline, where D12 states timeout plus twice the grace.
- Card 12's "the farm path skips nothing a local attempt runs" is false:
  a farm command has no carried session memory cap and no low-CPU-weight scope.
  Guard lines also reach the log twice, once as output and once from `finishTierRun`, and not stderr.
- Card 1's "neither end ever sends a frame over the cap" covers data frames only.
  A `RunRequest` or `RunResult` body is one frame, which `Conn.Send` refuses over 64 KiB.
- The caller's `GOROOT` and `GOTMPDIR`, when set, reach farm commands unchanged.
- Card 6's process-cap row must start over 1024 real processes, since the cap is a constant with no request field.
