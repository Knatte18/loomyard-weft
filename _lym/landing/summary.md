# Fold the slow gatecli and loomcli tests into fewer broad ones

Measured per-package `go test` times before this change, run alone and with every package running at once:

| Package | Run alone | All packages together |
|---|---|---|
| `internal/gatecli` | 33 s | 86 s, 110–128 s late in the day |
| `internal/loomcli` | 44 s | 74 s |

`internal/gatecli` regressed when the farm integration tests landed; the slowest took 119 s, 61 s and 54 s.
`internal/loomcli`'s smoke tests each build a wired hub and a tmux server, so each added check is expensive.
That cost is the reasoning for folding checks into rigs that already run; no per-test timing backs it.

This change is deletion-only test work.
It merges narrow tests into broad ones that catch most regressions and drops tests that cover a single corner.
No production code changes.
`internal/fabricengine`, also over a minute, is left out; its tests are cut with its redesign.

## `internal/gatecli` farm integration tests

- The farm attempt test drops the drain refusals, the passing and failing `go test` runs, and low free space.
  It now needs one farm; the removed `go test` rows are the ones that ran a Go build.
- The fallback rows that each started a farm are dropped: a refused lease, an unsendable tree, a single shortage.
- The carried-pass test folds into the stalled-client test.
- The wait that moves to this machine folds into the farm status test.
- The modules subtest is dropped, since the download subtest makes the same send.
- Some dropped assertions have no remaining test:
  the passing run's recorded host, transfer and wall time, and the failing run's test count with its first line.

## `internal/loomcli` smoke tests

- A start check that needs no rig of its own now joins a rig that already runs a start.
  The watchdog spawn joins the bootstrap lifecycle's strand step.
  The no-attach check joins the driver strand test's second bootstrap.
  The no-operator-strand check joins the same test after its first bootstrap.
- The standalone run smoke test is dropped.
  The lifecycle's died-driver step reaches its read-gate refusal through the driver.
  The bootstrap lifecycle's refused-read-gate step now also asserts that the poisoned status file stays in place.
  Nothing replaces its first subtest, which drove `loom run` from an existing seed
  and asserted a durable failed state, a recorded error, an unchanged current producer and an unchanged history length.
- The step wiring's wrong-parent subtest is dropped.
  The pre-bootstrap smoke test still asserts the refusal's envelope and message.
  Nothing replaces the way forward the subtest ran: remove the seed, re-seed with the recorded parent,
  and check that `loom step` dispatches Preflight.

The diff removes about 460 more lines than it adds.

## Design decisions

Tests stay few and broad, not one per case.
Where another test reaches the same code path, the narrow test is dropped.
Where none does, as listed above, the coverage is accepted as lost.

## To check by hand

- No timings were taken after the change.
  Run `go test` on `internal/gatecli` and `internal/loomcli` and compare against the table above.
- Confirm the lost coverage listed above is acceptable:
  the farm attempt record's host, transfer, wall time and failing-test count;
  the standalone `loom run` failed-state checks;
  the wrong-parent way forward through `loom step`.
- Confirm the poisoned-status assertion in `smoke_test.go` covers the persistence check the dropped standalone run test made.

## Merge danger

**Door:** two-way
**Blast radius:** tests
