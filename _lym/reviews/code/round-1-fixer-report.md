---
dispositions:
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer-report, round 1

F1 and F3 are `decision`-class findings held by the parent, so this report leaves them out.

## Changes

- F4, commit `93ae793ef`: `probeClosedPort` in `internal/farmserve/probe.go` returns the mirrored-networking message only for a timeout, found with `errors.As` to a `net.Error` whose `Timeout()` is true.
  Any other dial error returns `a connect to the closed loopback port %s failed: %w; way forward: check that the loopback interface is up`.
  The hang row still passes; no test drives the new branch, since F4 is not a coverage gap.
- F2 and F5, commit `42aa2b73a`: two rows in `TestStartProbes` in `internal/farmserve/probe_integration_linux_test.go`, plus a `listeningAddress` helper.
  - `ANamespaceStepThatFailsRefuses` passes `-test-read-only` a missing path and wants the cause `a runner's namespaces, mount steps or seccomp filter failed`.
  - `AClosedPortThatAcceptsRefuses` passes a test listener's address as `-test-closed-port` and wants the cause `was accepted`.
  - F2 and F5 share the test file, so they form one commit.
- Red-check of `TestStartProbes/ANamespaceStepThatFailsRefuses`, run through `lym gate test --tier 1`: with `probeNamespaces` returning nil on error, the row failed (`lymfarm --probe = exit 0`) and its `serve` half hung to the 60s bound.
- Red-check of `TestStartProbes/AClosedPortThatAcceptsRefuses`: with the accepted branch of `probeClosedPort` returning nil, the row failed (`lymfarm --probe = exit 0, output "1\n"`).
- I restored both breaks before committing, and the final run passed all seven `TestStartProbes` subtests.

## Self-check

All four forks returned a report, and none had a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
