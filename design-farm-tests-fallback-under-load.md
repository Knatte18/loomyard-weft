# Farm integration tests fall back to local under load

`farm-tests-fallback-under-load` · Note · bug, gate

Depends on: [`fabric-core-records-guards`](design-fabric-core-records-guards.md)

## Seen (2026-12-01)

In `dobby-tick-judges-all-runs`, `internal/gatecli` `TestFarmRunPassIsCarried` once ran its inner gate call on this machine instead of the farm, while two other worktrees ran tier2.
It passed on its re-runs.
The farm route seems to fall back to local under load, so a test that asserts a farm host goes red intermittently.
In `fabric-core-records-guards`, `PrebuiltCarriesTheCallersIdentity` ran its tier6 on this machine once in a Code round gate and passed 3 of 3 on re-runs; that run added the inner call's output to the test's failure message.
The first run also needed `5007da2cb`, which clears inherited lym variables in the farm tests' gate calls, because a darn session's environment turned the farm route off.

Its fixer then found the cause of `TestFarmRunMatchesLocal`'s flake: the test declared tier6 while a farm was connected, and fixed the test on that branch.
Once `fabric-core-records-guards` lands, check whether `TestFarmRunPassIsCarried` needs the same fix, then close this note.

## Idea

Find why the route falls back under load (`internal/gatecli/farmroute.go`), and make the farm integration tests either pin the route or print the inner gate's output and the fallback reason when they fail.
