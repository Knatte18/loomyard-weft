---
round: 2
focus:
  - "`lymnet/testkit/farmkit/probes/septim-osrelease` and its entry in `lymnet/testkit/farmkit/probes/sources.yaml`: are the bytes recorded from the real machine or covered by an explicit ruling, and do the entry's `command`, `date` and `note` describe only what actually happened, as PATTERN-test-stand-ins requires?"
  - "`lymnet/farmserve/probe_integration_linux_test.go#TestProbeReadersMatchThisHostsTables`: does a contract test compare the host's `/proc/sys/kernel/osrelease` with what the kernel-release recordings and `farmserve.ReadKernelRelease` assume, and would it fail if the reader or the file's shape diverged?"
  - "`docs/gate-farm.md` under `## When the server refuses to start`: do the listed refusals and remedies match what the server does in a WSL distribution and on a native Linux machine, including the Windows drive, `/etc/wsl.conf` interop and swap cases?"
  - "`lymnet/farmserve/probe.go#probeInWSL` against `peerservice.InWSL` (`lymnet/peerservice/wsl.go`, used at `lymnet/farmserve/peerservice.go`): can the two disagree on a machine that matters, does the change description state the detection choice truly, and does every line `probeInWSL` can emit name a cause and a way forward?"
  - "`lymnet/farmserve/probe.go#probeSwaps`: does the native way forward hold for every source of a boot-time swap, including zram and systemd swap units, and do the rows in `lymnet/farmserve/probe_test.go` pin its text?"
  - "Code changed since the diff base `ede59689a073d017f9dc023787b1a945a3a904ae` in `lymnet/farmserve`, `lymnet/peerservice` and `lymnet/testkit/farmkit`: do new or changed comments, flags and test setups agree with each other, and does any comment pin a count that the next addition would falsify?"
---

Every entry names a place and a question; none limits what severity the reviewer may give.
