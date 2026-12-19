---
round: 1
focus:
  - "`probeInWSL` and `ProbeMachine` in `lymnet/farmserve/probe.go`: WSL is told by the kernel release alone, while `peerservice.InWSL` and `internal/peercli/start.go` use further signs. Can the two disagree on a machine that matters, so that a WSL distribution skips the interop and drive probes? Does the fail-closed path on an unreadable release behave as its comment says, and is it covered by a test?"
  - "The new `farmserve` import of `peerservice`, and the export of `KernelReleaseFile` and `WSLKernelRelease`: is this allowed by the repository's package-boundary rules, and does it sit beside another definition of the same path or WSL test (for example `internal/desktoplauncher/locate.go`) that should be shared or is fine apart?"
  - "Callers that point the start probes at test files: does every test or harness that passes `-test-swaps`, `-test-mounts` or `-test-wsl-conf`, or builds a `farmserve.Probes`, also set the kernel release where its result depends on it? Which integration or other tier tests reach the changed probes or `farmkit.ProbeFlags`, and do they behave the same on a native Linux host and in WSL?"
  - "Text outside the diff that still states the swap, interop or Windows-drive demands as applying to every farm machine (package docs, `docs/`, operator-facing setup text): did the change leave any of it wrong?"
  - "The `septim-osrelease` entry in `lymnet/testkit/farmkit/probes/sources.yaml` is marked rebuilt rather than recorded: do the repository's rules for recordings permit that, and do the entry's `command`, `date` and `note` fields agree with each other?"
  - "The decision record asks that the swap probe choice be recorded as a decision and that the proof be rows in the existing table test: does the change description carry the choice and its reason, and do the new and reshaped `TestProbeMachine` rows actually fail if the WSL gating or the native way forward is reverted? Do the rows' `wantAbsent` strings match text the probes can emit?"
---
Seeded from the decision record, the commit message and the committed diff (one commit, nine files under `lymnet/`). No verdict is implied by any entry.
