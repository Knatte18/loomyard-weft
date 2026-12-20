# Fold adoptcli's hub tests into flows that build each hub once

All of `internal/adoptcli`'s test processes are git calls, and most came from hubs built per test or per table row.
Its hub tests now build each hub once and check many outcomes on it.
Only test files change, and every rule the folded tests checked stays as a step or a row.

| `internal/adoptcli` | Before | After |
|---|---|---|
| Processes | 587 | 453 |
| Git calls | 587 | 453 |
| Top-level tests | 24 | 20 |

The package's cost baseline is not edited here: it follows the package down when the change lands.

## What a reviewer should know

- `TestBeamHubFlow`, in the new `beamhub_integration_test.go`, replaces five tests that each built a hub with the beam `b`:
  the three `lym adopt` command tests from `adopt_integration_test.go` and the two hold-check seam tests of the deleted `holdcheck_integration_test.go`.
  It builds one hub with the beam `b` and the task pair `p`, and runs their cases as ordered steps.
  A failed step ends the flow, since each step reads the board entries, owners, holds and pause entries the steps before it left.
- The step order is chosen so each step finds the state it needs.
  The seam step records `otherbox` as the beam's owner.
  The `--here` step then takes the beam over for this machine, so it still sees no hold written.
  The check-lock step plants its hold over root after that.
  The pause-record step runs last, so no earlier step reads its pause entries.
- The flow lives in the package's internal test package, because the hold check's hub-filled seams are unexported.
  The command steps reach the verb through `Command()` there.
- `TestReadDeployState` builds one hub and commits the prime one commit ahead once.
  Its rows run in order, not in parallel, and each commits its landing config only when it differs from the previous row's.
- `TestAdoptIntegration_SecondCloneTakesOver` keeps its own two-clone hub, since no other test shares its shape.

## Merge danger

**Door:** two-way
**Blast radius:** tests
