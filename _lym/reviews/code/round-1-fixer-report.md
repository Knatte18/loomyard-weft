---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both findings are in commit `435f95906`, made by an earlier fixer session.
This session checked both against the tree and kept them as they are.

- **F1:** the commit carries the proposed `Root-Cause:` trailer, and its body names `TestUntilStop_EnvelopeCurrency`
  and says the trailer does not concern the comment change.
  The cause matches `internal/shedverbs/loop.go:431-434`.
- **F2:** replaced the `ownToolchains` comment line in `internal/gatecli/farmrun_integration_linux_test.go`
  with the proposed one.

No test was added or changed, so none was red-checked.

`lym gate test --guards ./internal/gatecli` passed on the farm: tier0, its vet, and the tier0 and tier1 guard tests.
The farm flow tests of `internal/gatecli` were not run; the change is one comment.

## Self-check

No fork reported a finding.

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
