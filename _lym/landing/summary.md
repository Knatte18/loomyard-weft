# Treat a farm's own faults as infrastructure faults, not failed gates

A farm machine short of space, with a damaged build cache or with another build of lym failed a gate as if the tree were wrong.
Finalize then spawned a fixer for code no gate had judged.
Each such case is now an infrastructure fault: the farm retries it, no fixer gets it, and the call says that the farm gave no verdict.

- **Truncated cgo file.**
  On a full RAM root a build step can end well and still leave its output cut short, and Go then stores the cut file in its build cache.
  After a run during which the root was low on space, the farm drops every build cache entry written since the run's start,
  and it does not keep that run's build.
- **Damaged build-cache entry.**
  The farm server watches a run's output for a parse or vet failure in a build-cache file or a generated cgo file.
  It drops the damaged entries and reports the run as a cache fault, which the caller counts as no verdict and reruns.
  A test that prints such a message is not taken for one.
- **Free space.**
  The farm measures its RAM root again after each grant, against a floor that rises with the runs that hold slots.
  It reclaims space, or holds the next run back, until the root has room.
- **Build skew.**
  A call that may only run on a farm now checks the peers before its first run.
  When a later run needs a peer and none can take it, the call fails before it queues for a slot.
  While a deploy runs, it waits for the release to reach the peer, as before.
  The refusals name that wait as the way forward.
- **Finalize.**
  A call in which no failed run judged the code closes with a `lym gate test: farm fault:` line
  when the farm gave a run and its rerun no verdict, or no peer took a run.
  `verifytree` reads the line as `FarmFault`.
  A landing gate then halts as `no-failing-run`, with no fixer and no attempt spent, and a batch gates its chain again first.

Closes #521
Closes #523
Closes #524
Closes #529
Closes #530

## Design decisions

- A call placed by `--host farm` or `beam.gate_host: farm` now reruns a run the farm failed on a farm, never on this machine.
  Before, only a finalize call and a kept-off language row did so.
  A budget re-run the farm cannot do leaves the budget unconfirmed.
- Tests that skipped for a program the farm lacks still run on this machine, as does a run that cannot be sent to any farm.
- No way forward of a farm failure names `--host local` any more.
- A farm fault reuses the halt kind `no-failing-run`, which is already transient, so drivers need no new kind.
- A real test failure beside a farm fault still judges the code: the farm fault line is then left out, and the fixer runs.
- With no deploy running, a peer that lacks this machine's release still fails the call at once, since no release is on its way.
- `TestRunSession` checks the low-space flag in the table of what a run leaves in the build cache, over a script runner.
  A command that passes under the installed runner is still covered by the row whose nested user namespace is refused.

## Check by hand

- The farm's part, which is the space check, the cache repair and the cache fault report, works only once the release is deployed to the farm machine.
  An older farm sends no cache fault, and the caller then judges the run as before.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` in `internal/gatecli` has a changed assertion and was not run:
  `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks)$'`.

## Merge danger

**Door:** two-way
**Blast radius:** gates
