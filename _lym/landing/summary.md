# Gate: timeout skips suspended time; targets narrow a marked key

Two fixes to `lym gate test`, in the tier run and in target selection.

## A tier's `timeout_min` counts only awake time (#295)

A tier the host hibernated through was killed on waking as past its `gate.tiers.<tier>.timeout_min`.
The report then sent the reader after a hang or a higher limit, and neither applied.
`withTimeoutMin` (`internal/gatecli/tierrun.go`) took the wall clock whenever it had run further than the monotonic one, so every hour of the suspend was charged against the bound.

The bound now reads only the monotonic clock, at each poll of at most `timeoutMinPoll`.
On Linux that clock stands still through a suspend.
Some platforms' monotonic clock goes on counting through one, so a poll whose reading ran more than one poll past the wait it asked for counts only that wait.
A tier that hangs while the host is awake still times out as before.
The build step's `gate.build.timeout_min` and the `--copies` shared prebuild use the same bound and change the same way.

## Explicit targets beside a marked key narrow its call (#298)

`lym gate test --gate upkeep <package> -- -run <test>` dropped the key's marked scope for the explicit targets.
It then ran the key's listed tier0 over the package, so a tier1 test marked `//lym:only upkeep` skipped and the call exited 0.
A key of scope `marked` now keeps its scope beside explicit targets: its guard step runs the marked tests in the packages the targets name, each under its file's tier.

- A target names a package by its path relative to the scanned module (`./x`, `.`), and one ending in `/...` names the packages below it too.
  An import path names none.
- Targets that name no package holding a test marked for the key refuse the call.
  The refusal names `lym gate test --tier <its tier> <its package> -- -run <its name>`, which holds no test back, for a test the key does not reach.
- `--copies` beside a marked key is refused, since the guard step that runs its tests runs no copies.
  Before, such a call copied the key's tier0 over the targets, which ran none of the marked tests.

Keys of other scopes keep the old rule: explicit targets replace the key's scope.

The darn writer's step for its single measuring call now also names that `--tier` call with no `--gate`, for a test the measuring key does not run (`contracts/stencils/darn/darn-fragment-make-change-gated.md`).

## Design decisions

- For #295 the bound leaves suspended time out, rather than detecting a suspend and rerunning the tier: a rerun would repeat work the suspend did not spoil, and leaving the time out needs no extra state in the run record.
- For #298 the call runs the marked tests rather than refusing: the call names the package and the key, so running what they select is the reading the caller meant.
- A caller's own `-run` after `--` comes before the guard step's `-run '^(<names>)$'`, so go test applies the guard step's filter, and a narrowed call runs every test marked for the key in each named package.
  This is how every guard step already treats the caller's filter, and the change leaves it so.

## Tests

- `TestWithTimeoutMin` (`internal/gatecli/tierrun_test.go`) drops the rows that pinned the wall clock ending the bound.
  It adds a suspend between two polls that keeps the time left on the bound, and a poll late by less than a poll that counts in full.
- The marked-key subtest in `internal/gatecli/scopes_integration_test.go` now pins a target naming the package, `./...`, and a target with no marked test, which is refused.
  With a tier1 test marked in the package, the target runs it under tier1 beside the tier0 one.
  The old row that pinned tier0 over the targets is replaced.
- `TestRunTierCopies`'s key rows in `internal/gatecli/copies_test.go` add the refused marked key.

## Merge danger

**Door:** two-way
**Blast radius:** gate
