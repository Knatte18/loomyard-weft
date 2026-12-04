# Root-mode .NET farm test fails: apt-get install refused the dpkg lock

`farm-rootmode-test-apt-lock` · Task · bug, farm, gate, dotnet · starting · Worktree-Create

Depends on: [`farm-test-apt-lock-denied`](design-farm-test-apt-lock-denied.md)

## Seen (tidy, 2026-12-04, `lym gate test --gate upkeep --host local`)

`TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (tier2, `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:78`) fails.
The test farm refuses the lease, and tier0 runs on this machine instead:

```
the farm could not install libicu-dev: apt-get install exited 100: E: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied); E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), are you root?
```

Log: `_bolt/.lym/gate/runs/20261204T105850Z-tier2-3687664.log`.

The test runs since `gate-core-limit-soft` (`f653c2ddb`) removed the core-file limit it skipped on under a gate.

## Relation to `farm-test-apt-lock-denied`

That running task names two other tests.
Its branch, read at `77d545f5d` before landing, stops only a non-root server from installing packages
and makes this test fail at once on a refused provisioning.
A root-mode server in a user namespace would still run `apt-get install` against the host's dpkg lock.

## Idea

Once that task lands, run this test again.
If it still fails, give the root-mode test farm a stand-in package tool (`-test-apt-get`) or a dpkg status that already holds the packages.
