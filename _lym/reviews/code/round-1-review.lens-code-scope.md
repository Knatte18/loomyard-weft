```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the decisions are the three goal points under `## Change`:

- **G1** — run the interop and Windows-drive probes only in a WSL distribution; a machine with no WSL settings file passes them.
- **G2** — on native Linux, either give the swap probe a Linux way forward (`swapoff` and the fstab line) or drop it, decided from why the probe exists, and record the choice as a decision.
- **G3** — prove it with rows in the probe's existing table test: a native Linux machine with swap and no `/etc/wsl.conf`.

**Per change:**

- **C1 — WSL gating in `ProbeMachine`** (`lymnet/farmserve/probe.go`): `probeInWSL`, `ReadKernelRelease`, `Probes.KernelRelease`, the `DefaultProbes` entry, and interop and drives appended only when `inWSL`. Traces to G1.
- **C2 — swap way forward by machine** (`probe.go`): `probeSwaps(path, inWSL)`, the `fileSystemTable` constant, and the doc comment giving the probe's reason. Traces to G2. The `probeWindowsDrives` text now uses `fileSystemTable` instead of the literal `/etc/fstab`. That edit is forced by C2: PATTERN-code-conventions requires one named constant once the constant exists.
- **C3 — `peerservice` exports `KernelReleaseFile` and `WSLKernelRelease`** (`lymnet/peerservice/wsl.go`). Forced by C1: it shares one WSL-kernel test and one path constant instead of a second literal.
- **C4 — `-test-kernel-release` flag and its doc** (`lymnet/farmserve/modes.go:214-216,419`). Forced by C1. Without it, the subprocess servers in tests would read the host's real release, and on a native Linux host they would skip the probes their rows assert.
- **C5 — farmkit recordings** (`lymnet/testkit/farmkit/probes.go`, `probes/neve-osrelease`, `probes/septim-osrelease`, `probes/sources.yaml`): `NeveKernelRelease`, `SeptimKernelRelease`, the `ProbeFlags` entry and the source entries. Forced by C1 and C4, for the G3 rows and for kit servers that keep probing as WSL. PATTERN-test-stand-ins requires the `sources.yaml` lines.
- **C6 — package doc** (`lymnet/farmserve/doc.go:42-47`). Forced by C1 and C2, whose behaviour the old text stated wrongly.
- **C7 — `TestProbeMachine`** (`lymnet/farmserve/probe_test.go:18-77`): reshapes the existing table test `TestProbeMachineRefusesRoot` and adds the native-Linux row and a WSL contrast row. Traces to G3. The rename follows from the test's wider purpose: the old name would no longer be true. The WSL row proves the gating in the other direction.
- **C8 — `TestProbeReaders` rows for both kernel-release recordings** (`probe_test.go:118-127`). Forced by C5. PATTERN-test-stand-ins requires the reader to run over every recording at tier0.

**Per decision:**

- **G1** — built by C1, with C3, C4, C5 and C6 as forced edits. The clause about a machine with no WSL settings file is read as a machine that is not WSL: the summary says "A machine whose release does not name WSL passes both, with or without an `/etc/wsl.conf`." The C7 native row holds this with `missingWSLConf`. A WSL distribution with no settings file still fails interop, which the WSL row and the integration row `AMissingWSLSettingsFileRefuses` keep. That reading is consistent with G1's first clause, so it is no finding.
- **G2** — built by C2. The choice (keep the swap probe, give it a Linux way forward) and its reason are recorded in `_lym/landing/summary.md` under `## Design decisions` and in the commit message of 13807cbf. The record's own `## Decisions` section is empty, but the record is not the diff's subject, and the change description carries the decision. No finding.
- **G3** — built by C7 (`ANativeLinuxMachineWithSwapAndNoWSLSettingsIsRefusedForItsSwapAlone`).

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none; my inherited context already held everything this lens needed. I created no throwaway repository.
