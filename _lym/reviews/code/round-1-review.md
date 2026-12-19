---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: lymnet/testkit/farmkit/probes/septim-osrelease:1
    summary: The Septim kernel-release recording was written by hand, rebuilt from other entries' version lines, which PATTERN-test-stand-ins forbids for an outside thing; its sources.yaml entry also claims a command run on 2026-11-29 that its note says never ran.
    fix: "The fixer cannot make this recording, so the run's parent decides between two choices. (a) The operator runs `cat /proc/sys/kernel/osrelease` in Septim's WSL2 distribution. The file `lymnet/testkit/farmkit/probes/septim-osrelease` takes that output byte for byte. Its `sources.yaml` entry (lines 30-35) takes the real date and drops the `note: Rebuilt, not recorded...` line. (b) The parent rules that the rebuilt file is accepted as it stands. Under either choice, the entry's `command` and `date` must not claim a run that did not happen. Under (b) the `date` is 2026-12-19, the day the file was written, and the `command` names how it was rebuilt, not `cat /proc/sys/kernel/osrelease`."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: lymnet/farmserve/probe_integration_linux_test.go#TestProbeReadersMatchThisHostsTables
    summary: The diff adds a new recording of the operating system, the kernel release, and its reader ReadKernelRelease, but no contract test compares the host's /proc/sys/kernel/osrelease with what the recording assumes, as PATTERN-test-stand-ins requires.
    fix: "Add a `KernelRelease` subtest to `TestProbeReadersMatchThisHostsTables` beside `Swaps` and `Mounts`. It calls `hostTable(t, peerservice.KernelReleaseFile)`, importing `github.com/Knatte18/lymnet/peerservice`, which is exported and already imported by `lymnet/farmserve`. It asserts that the host's file is one line, that the line has the same field count as `recordedLines(t, recordings.NeveKernelRelease)[0]` (one), and that `farmserve.ReadKernelRelease(copied)` returns that line with no error. Extend the test's doc comment so it names the kernel release too. Unverified: that the subtest fails once `ReadKernelRelease` stops trimming the line end. Run it through `lym gate test --tier 1 ./lymnet/farmserve`."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:833
    summary: The operator doc's list of start refusals still names the Windows drive and wsl.conf interop refusals for every machine, and gives only the .wslconfig way forward for swap. After the change a native Linux machine gets neither WSL refusal, and its swap way forward is swapoff plus /etc/fstab.
    fix: "In `docs/gate-farm.md` under `## When the server refuses to start` (lines 833-850), mark the bullet `a Windows drive is mounted in the distribution` and the bullet `/etc/wsl.conf lacks [interop] enabled=false` as applying only in a WSL distribution, which the kernel's release naming Microsoft tells. After the paragraph on `.wslconfig` and `wsl.conf` causes (line 849), add that on a machine outside WSL a swap is turned off with `sudo swapoff -a` and by removing its line from `/etc/fstab`. The own-user section points here (line 438), so no further edit is needed there."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/probe.go#probeInWSL
    summary: WSL is told by the kernel release alone. A WSL2 distribution on a custom kernel whose release lacks microsoft passes as native and skips the interop and drive probes, while the same server's peerservice.InWSL (farmserve/peerservice.go:337) still calls it WSL from WSL_DISTRO_NAME or the WSLInterop file. The change description's premise that the other signs cannot be used is false, since they only add.
    fix: "Let `probeInWSL` also count the WSLInterop file's existence as WSL. Export the path from `lymnet/peerservice/wsl.go` as `WSLInteropFile`, the way `KernelReleaseFile` is exported. Add a `Probes.WSLInterop` field that defaults to it in `DefaultProbes`, a `-test-wsl-interop <path>` flag in `serveOptions` beside `-test-kernel-release`, and the flag in `farmkit.ProbeFlagsWithPolicy`, pointed at a missing path. Then in `probeInWSL`, an existing `probes.WSLInterop` path returns true before the release is read. Give the native row of `TestProbeMachine` a `WSLInterop` under `t.TempDir()` that does not exist, so the row holds on a WSL host. Update the change description's design decision on detection to match. Unverified: that no other test builds a `farmserve.Probes` whose result changes. The grep found only `probe_test.go`."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/probe.go#probeSwaps
    summary: The native way forward names only /etc/fstab and promises no swap returns at the next boot. A swap from zram or a systemd swap unit has no fstab line, so it does come back.
    fix: "In `probeSwaps`, make the native `wayForward` read: run `sudo swapoff -a` and remove what turns each swap on at boot, its line in `fileSystemTable` or its systemd swap or zram unit. The `want` string of the native row in `lymnet/farmserve/probe_test.go` then ends at `remove what turns each swap on at boot`. Unverified: that the row still fails once the native way forward is reverted to the WSL text. It should, since the prefix differs."
  - id: F6
    severity: NIT
    class: consistency
    origin: handler
    location: lymnet/farmserve/modes.go:214
    summary: The mode doc comment pins a tally, Four flags replace the files the start probes read, which goes stale when a probe file flag is added or removed.
    fix: "In `lymnet/farmserve/modes.go` line 214, replace `Four flags replace the files the start probes read.` with `These flags replace the files the start probes read.` and keep the next two lines."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: lymnet/farmserve/probe.go#probeInWSL
    summary: An unreadable kernel release comes out as a refusal line with no way forward, against ProbeMachine's own doc line that each line names the cause and the way forward.
    fix: "In `probeInWSL`, return `fmt.Errorf(\"%w; way forward: make %s readable to the farm server, or start it where the kernel's release can be read\", err, path)` in place of the bare `err`. The native row's `wantAbsent` entry `kernel's release` still holds, since that row's file is readable."
---

### [BLOCKING] The Septim kernel-release recording is rebuilt, not recorded

**Location:** `lymnet/testkit/farmkit/probes/septim-osrelease:1`, `lymnet/testkit/farmkit/probes/sources.yaml:30-35`

**Issue:** PATTERN-test-stand-ins, "Something outside the repository", says what a stand-in answers "is recorded from the real thing, never written by hand".
The kernel release belongs to the operating system, which is outside the repository.
The background allows a rebuilt recording only under "The LLM session", where a `tier3` contract test can record it again.
The entry disagrees with itself as well: its `command` and `date: 2026-11-29` describe a run that its `note` says never happened.
The constraint is violated, so the finding is BLOCKING.
Only the operator can record on Septim, or the parent can accept the file, so the class is `decision`.

### [BLOCKING] No contract test holds the kernel-release recordings to a real host

**Location:** `lymnet/farmserve/probe_integration_linux_test.go#TestProbeReadersMatchThisHostsTables`

**Issue:** The PATTERN-test-stand-ins rule line states "an outside one is a recording, one per boundary, held by a contract test".
The contract test compares the host's `/proc/swaps` and `/proc/mounts` with their recordings, but nothing compares `/proc/sys/kernel/osrelease`.
The tier0 `TestProbeReaders` rows cover the reader over the recordings, but not the recordings against the real file.

### [MEDIUM] The operator doc still lists WSL-only refusals for every machine

**Location:** `docs/gate-farm.md:833`

**Issue:** `## When the server refuses to start` lists "a Windows drive is mounted in the distribution" and "`/etc/wsl.conf` lacks `[interop] enabled=false`" as refusals for every server.
Its only swap remedy is the `.wslconfig` step.
After the change neither WSL refusal applies off WSL, and the native swap way forward is different.
The own-user section, which a native machine's operator reads, points to this list at line 438.

### [LOW] WSL detection is narrower than the repository's own detector

**Location:** `lymnet/farmserve/probe.go#probeInWSL`

**Issue:** Focus entry 1 asks whether the two detectors can disagree on a machine that matters.
They can on a WSL2 distribution started on a custom kernel (`kernel=` in `.wslconfig`) whose release lacks "microsoft".
That machine still has the WSLInterop file while interop is on, which is the very case the interop probe exists to refuse.
The same process's discovery (`lymnet/farmserve/peerservice.go:337`) would call it WSL.
The change description justifies the narrowing by saying the other signs are missing under a systemd unit, but a missing sign only fails to add; it never wrongly removes.
The finding is LOW because a run's protection from interop rests on masking `/run` and refusing vsock, as `doc.go` states.

### [LOW] The native swap way forward misses swaps that /etc/fstab does not hold

**Location:** `lymnet/farmserve/probe.go#probeSwaps`

**Issue:** A swap from zram or a systemd swap unit has no fstab line, so the promise "so no swap returns at the next boot" fails there.

### [NIT] A perishable tally in the mode doc comment

**Location:** `lymnet/farmserve/modes.go:214`

**Issue:** "Four flags" pins a count that the next probe file flag falsifies with nothing to signal it.

### [NIT] The kernel-release refusal names no way forward

**Location:** `lymnet/farmserve/probe.go#probeInWSL`

**Issue:** `ProbeMachine`'s doc says "Each line names the cause and the way forward".
The new line `farmserve: read the kernel's release: ...` names only the cause.

## Focus verdicts

- Fail-closed path, focus entry 1: an unreadable release returns `(true, err)`, so the WSL probes run and the error joins the refusal, as the comment says.
  No row asserts it.
  The `RootIsRefused` rows reach it with an empty path but check only the root line.
  `/proc/sys/kernel/osrelease` is always readable, so this is no critical case under the test-economy rule, and no finding.
- Package boundaries, focus entry 2: `farmserve` already imports `peerservice` (`lymnet/farmserve/peerservice.go:337`), and the farm layer may import the network layer under PATTERN-network-module.
  The export is allowed.
- Callers, focus entry 3: every server start in tests goes through `farmkit.ProbeFlags` or `ProbeFlagsWithPolicy`, which now pass the Septim release.
  Tests behave the same on a native host and in WSL.
- Text outside the diff, focus entry 4: see F3.
- `septim-osrelease`, focus entry 5: see F1.
- The decision and the rows, focus entry 6: the change description's `## Design decisions` carries the swap choice and its reason.
  Reverting the gating makes the native row name "interop", which its `wantAbsent` catches.
  Reverting the native way forward fails its `want`.
  The WSL row's absent strings match text the probes can emit.

## Rejected

- The lens code-affected-set's LOW on the copies of the WSL-kernel test in `internal/peercli/start.go` and `internal/desktoplauncher/locate.go`: both predate the diff, and the diff adds no copy and touches neither file. Moving them is outside this task's scope.
