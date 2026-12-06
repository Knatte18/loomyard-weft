# Fast configsync tests: cheaper profile key moves, I/O-free hub decisions

`internal/configsync` was the slowest tier0 package, at 12 to 14 s for 13 test functions.
A hub-wide reconcile of `profiles.yaml` moves every profile's recipe block through `configreg.MoveSettings`, one block at a time.
For each block it rebuilt the module registry twice, which also re-parses the run-profile template,
and parsed the whole file once per cross-module entry and once per module with moved keys.
Every test that touched `profiles.yaml` paid that cost up to three times per row, across every registered module.

## What changed

- `configreg.SettingsMover` reads the registry's move tables once.
  Its `Move` parses the object once and runs a cross-module expansion only for an area the object holds.
  It runs a module's own moves only when the object holds one of that module's old keys.
  A block with nothing to move now costs one parse.
  Prefix keys are matched whole, since a profile name may hold a dot.
  `MoveSettings` keeps its contract as a mover built for one call.
- `ReconcileHubWideAt` is split into a shell and a decision.
  The shell reads each module's board file, prime copy and template base, and writes what comes back.
  `decideHubBaseFile`, in the new `hubbase.go`, holds every seed, follow, move and prune rule and does no I/O.
  The profile blocks of one file move through one `SettingsMover`.
- The seed, follow, prune and recipe-drop tables now call `decideHubBaseFile` on in-memory bytes.
  Their rows keep their inputs and expected results; the seed table loses its `loadUnchanged` field, whose check moved to the shell test.
  A second decision over the first one's output stands in for the second apply.
- `TestReconcileHubWideAt_WritesOnlyOnApply` keeps what only the shell shows:
  - a dry run writes nothing;
  - an apply seeds an absent file from the prime's copy, writes each changed file and the absent template base once,
    and leaves an absent repo default absent without `SeedDefaults`;
  - a lens file under a `lens_set` loads the same before and after;
  - a second apply writes nothing;
  - an unreadable template base fails both runs, naming the base.
- The research index and the remeasure report record the outcome, and `configreg`'s package doc mentions the mover.

## Coverage kept

Each assertion of the converted tests is either still a row over the decision or now sits in the shell test.
The dry-run byte checks, the "hub file untouched after a refusal" checks, the lens load check and the unreadable-base row went to the shell test.
`ReconcileAll`'s tests, the cross-module move tests and the failure-naming test are as they were;
they already ran in milliseconds once the profile move stopped dominating.

## Design decisions

- The fix to the move lives in `configreg`, outside the package whose tests it speeds up.
  The time was in production code that every hub reconcile runs, so cutting only the tests' calls would have left the cost in place.
- The shell reads the prime's copy for an absent board file and lets the decision pick whether to use it.
  An absent per-worktree file without `SeedDefaults` is left unread beyond the board file, as before,
  so an unreadable template base beside such a file does not fail the run.

## Measurements

Each figure is the package's test time that `go test -count=1 -v ./internal/configsync` reports, two runs each:

| Commit | Run 1 | Run 2 |
|---|---|---|
| before (`b7fffd259`) | 12.36 s | 14.23 s |
| after (`78679cd61`) | 1.94 s | 1.62 s |

The after figures predate the last commit of the branch, which moved the early return in `readHubBaseFile`; they were not re-measured on it.

## To check by hand

- `readHubBaseFile` in `internal/configsync/configsync.go` was changed to return before reading the prime's copy or the template base
  for a non-hub-wide absent file without `SeedDefaults`, matching the old loop's early `continue`.
  No test pins this: check that an unreadable `models` template base beside an absent `models.yaml` still lets a hub reconcile without `SeedDefaults` succeed,
  as it did before, since callers such as `internal/fabriccli/fabric.go` and `internal/fabriccli/clone.go` pass `Apply` alone.

## Merge danger

**Door:** two-way
**Blast radius:** config
