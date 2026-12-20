# Fold shedcli's hub tests onto one hub and one task pair

`internal/shedcli` ranks among the costliest test packages by the processes and git calls its tests start.
It built two hubs and seven task pairs for its hub-backed tests:
the parity scenario added a fresh pair for each of its loom-side steps,
and the stale-stamp test built a hub and a pair of its own.
Every hub-backed case now runs as a step of `TestParity_Scenario` over one hub and one task pair, built once.
The stale-stamp check moves from `stalestamp_integration_test.go`, now deleted, into that scenario.
No production code changes.

| Figure | Before | After |
| --- | --- | --- |
| Processes | 329 | 167 |
| Git calls | 329 | 167 |
| Top-level tests | 18 | 17 |

Before is the package's recorded baseline on the farm machine.
After is one passing run of the package's integration tests on the same machine;
the only later change on the branch is to comments in `parity_test.go`.

## Design decisions

- The pair is seeded at the default run-id once, in the scenario's setup.
  Each step then puts in place the state it asserts on, such as a status file or a held run lock,
  and a held lock is released when its step ends.
- The step order matters, and the scenario's doc comment states why:
  the stale-stamp step runs first, because the first verb over a hub stamps it with the running build
  and a stamped hub skips the reconcile;
  the run step needs the pair before any status file exists;
  and the lightweight-wiring step breaks the pair's loom config, so it runs last.
- The assertions of the folded tests are unchanged; only their fixtures are shared.

## Merge danger

**Door:** two-way
**Blast radius:** shedcli
