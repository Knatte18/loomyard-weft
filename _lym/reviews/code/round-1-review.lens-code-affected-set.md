```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **The `ProbeMachine` gating and the new `Probes.KernelRelease` field.**
   - Covered: every server start in tests goes through `farmkit.ProbeFlags` or `ProbeFlagsWithPolicy`. That includes `TestStartProbes` and the entry, handoff, ownuser, ramroot and listenerdial tests in `lymnet/farmserve`, and the `internal/gatecli` and `internal/farmlive` integration tests.
   - `ProbeFlags` now passes the Septim kernel release, so these tests probe as WSL on a native host and in WSL alike.
   - No test starts serve or probe mode without `ProbeFlags`. A grep found only `lymnet/farmwire/pairing_test.go`, which starts no server.
   - The `TestStartProbes` row `AMissingWSLSettingsFileRefuses` still refuses, because the kernel release is WSL.
   - Not covered: `docs/gate-farm.md`, see finding 3.
2. **The `-test-kernel-release` flag (`modes.go`).**
   - Covered: the mode doc comment and `ProbeFlagsWithPolicy`. No doc or PATTERN text lists the test flags.
3. **The `probeSwaps` way forward off WSL (new message).**
   - Covered: the WSL text is unchanged, and the tests asserting `lists the swap /swapfile` still match.
   - Not covered: the operator doc names only the `.wslconfig` way forward, see finding 3.
   - The PATTERN-refusal-way-forward entry covers webster, shed and loom refusals, not farm start probes, so it does not apply.
4. **`peerservice` exports `KernelReleaseFile` and `WSLKernelRelease`.**
   - Covered: `InWSL` uses both, and `lymnet/peerservice/doc.go:20` stays true.
   - The import is allowed: `farmserve` already imports `peerservice` (`lymnet/farmserve/peerservice.go:337`), and the farm layer may import the network layer.
   - Not covered: two copies of the same rule remain in lym, see finding 4.
5. **The new recordings `neve-osrelease` and `septim-osrelease`, and their `sources.yaml` entries.**
   - The tier0 reader test is covered: `TestProbeReaders` has rows for both.
   - The contract test is not covered, and the Septim recording breaks the recording rules, see findings 1 and 2.
6. **`farmserve/doc.go` and the `Probes` field comments.**
   - Updated, and consistent with the code.
7. **Commit message.**
   - It has a `Root-Cause:` trailer, no `Pattern-Departure:` trailer and no `Loosened-Check:` trailer.
   - No assertion was loosened: the root rows of the old test live on as rows of `TestProbeMachine`.
   - The directive declares no PATTERN changes.

**Findings**

1. **BLOCKING · design · `lymnet/testkit/farmkit/probes/septim-osrelease:1` and `lymnet/testkit/farmkit/probes/sources.yaml:30-35`**
   - The Septim kernel release was written by hand, not recorded.
   - PATTERN-test-stand-ins (`pattern/PATTERN-test-stand-ins.md`, section "Something outside the repository") says what a stand-in answers "is recorded from the real thing, never written by hand". The rebuilt-recording exception exists only under "The LLM session", where a `tier3` contract test can record it again.
   - The entry also contradicts itself:
     - `command: cat /proc/sys/kernel/osrelease` and `date: 2026-11-29` claim a run on that day.
     - The `note` says it was "Rebuilt, not recorded".
2. **BLOCKING · design · `lymnet/farmserve/probe_integration_linux_test.go:216` (`TestProbeReadersMatchThisHostsTables`)**
   - The diff adds a new kind of recording of the operating system, the kernel release, and a new reader, `ReadKernelRelease`.
   - The contract test only compares the host's `/proc/swaps` and `/proc/mounts` with their recordings (lines 224 and 240). It has no row for `/proc/sys/kernel/osrelease`.
   - PATTERN-test-stand-ins requires a contract test that drives the real thing and compares what is read from it with the recording.
3. **MEDIUM · consistency · `docs/gate-farm.md:833-850` ("When the server refuses to start")**
   - The section still lists, for every server:
     - "swap is on";
     - "a Windows drive is mounted in the distribution";
     - "`/etc/wsl.conf` lacks `[interop] enabled=false`".
   - Its only swap remedy is the `.wslconfig` setting with `wsl --shutdown` (line 849).
   - The own-user section sends readers to this list: "beside the other start probes the last section lists" (`docs/gate-farm.md:438`).
   - After the change, a native Linux machine is not refused for the drive or interop, and its swap way forward is `sudo swapoff -a` plus `/etc/fstab`. The doc says neither.
4. **LOW · consistency · `internal/peercli/start.go:26-27,43-51` and `internal/desktoplauncher/locate.go:27-28`**
   - The diff exports `peerservice.KernelReleaseFile` and `peerservice.WSLKernelRelease` "so the probe and `InWSL` share one test for a WSL kernel".
   - lym still holds its own copies: `wslKernelMark = "microsoft"` with its own `strings.Contains` check, and `desktoplauncher.KernelReleasePath = "/proc/sys/kernel/osrelease"`.
   - PATTERN-code-conventions asks for one named constant per stale-able path.
   - lym may import `lymnet/peerservice`, so `wslDistro` could use `peerservice.WSLKernelRelease`. The duplication predates the diff, so this is low.

I created no throwaway repository.

Tool calls:
1. One Bash call that read `docs/gate-farm.md` 381–445 for probe and swap text, and grepped the docs and PATTERN files for the probe test flags and the kernel release. It also listed the test functions of `probe_integration_linux_test.go` to find a contract test, found test files that start serve or probe mode without `ProbeFlags`, and grepped `pattern/PATTERN-refusal-way-forward.md`. My context lacked the own-user doc section, the contract test's existence, the callers that do not use `ProbeFlags`, and the scope of the refusal rule.
