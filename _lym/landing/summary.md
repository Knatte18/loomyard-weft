# Fold adoptcli's hub tests into flows that build each hub once

`internal/adoptcli` ranks among the costliest Go test packages by processes and git calls, and it built hubs per test or per table row.
This change builds each of those hubs once.
Only test files change.

| `internal/adoptcli` | Before | After |
| --- | --- | --- |
| Processes | 587 | 453 |
| Git calls | 587 | 453 |
| Top-level tests, without `TestMain` | 24 | 20 |

- The tests that each built a hub with a beam, and the bolt-hold drop test, whose hub had none,
  are now ordered steps of `TestBeamHubFlow`, in `beamhub_integration_test.go`, over one hub.
  `holdcheck_integration_test.go` is deleted.
  Later steps run on the board entries, owners and holds that earlier steps left, so a failed step ends the flow.
  The step for `--here` therefore takes the beam's ownership over from the other machine that the step before it recorded.
- The rows of `TestReadDeployState` share one hub and no longer run in parallel.
  A row commits its landing config when it differs from the previous row's.

## Merge danger

**Door:** two-way
**Blast radius:** adoptcli
