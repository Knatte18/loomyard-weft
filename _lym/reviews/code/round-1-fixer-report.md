---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed wording was extended to match F4 and F5: the doc also names the WSLInterop file as a sign of WSL, and the systemd swap or zram unit beside the /etc/fstab line."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F2 (`346c86deb`): added the `KernelRelease` subtest to `TestProbeReadersMatchThisHostsTables`.
  Red-checked: with `ReadKernelRelease` returning the untrimmed file, the subtest ran and failed on the trailing newline.
- F3 (`a70c4e6f3`, fixed differently): `docs/gate-farm.md` marks the two WSL-only refusals, says how the server tells WSL,
  and gives the way to turn swap off outside WSL.
- F4, F5, F6, F7 (`d070d56c8`):
  - `probeInWSL` returns true when the WSLInterop file exists, before it reads the release.
    Added `peerservice.WSLInteropFile`, `Probes.WSLInterop`, `-test-wsl-interop` and the flag in `farmkit.ProbeFlagsWithPolicy`.
  - The native swap way forward names the fstab line and the systemd swap or zram unit.
  - The mode doc comment no longer counts the probe file flags.
  - The unreadable-release failure names a way forward.
  - `probe_test.go`: the native row holds a missing `WSLInterop` and the new way forward.
    Added a row for a present interop file with a release that does not name WSL.
  - Red-checked through `TestProbeMachine`: with the interop check removed, the new row failed;
    with the native way forward replaced by the WSL text, the native row failed.
  - F4's unverified point: a search of the tree found `farmserve.Probes` values built only in `probe_test.go`.
- Package doc (`af7091bbf`): `lymnet/farmserve/doc.go` states both WSL signs and every boot swap source.
- `_lym/landing/summary.md` updated for F4 and F5; `lym loom validate-description` passes.

Test runs after the probe changes: tier1 of `lymnet/farmserve`, `internal/gatecli` and `internal/farmlive` passed.
`TestNextestJUnitContract` in `internal/gatecli` ran on neither machine, since `cargo` is not on PATH.

## Self-check

- fix-code-correctness, MEDIUM, package doc stale on WSL detection: fixed as proposed.
- fix-proposal, MEDIUM, package doc stale on swap way forward and WSL detection: fixed as proposed.
- fix-code-consistency, MEDIUM, package doc stale on WSL detection: fixed as proposed.
- fix-code-consistency, LOW, package doc stale on swap way forward: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
