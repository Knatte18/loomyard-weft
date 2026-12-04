# Fix the root-mode .NET farm test's apt-get install on the dpkg lock

`TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` started its farm server without naming a package tool,
so the server ran the host's `apt-get` to install `libicu-dev`, which the .NET language adds to every .NET provision.
The server runs as root of a user namespace mapped to the test's uid, which cannot open the host's dpkg lock.
The farm therefore refused the lease and the test failed.

`startRootFarm` now gives the server the stand-in for `apt-get` through `-test-apt-get`.
The change touches tests and test support only.

## Design notes

- The stand-in moves from `farmserve`'s tests to `farmkit` as `AptStandIn`, so `gatecli` and `farmserve` tests share it.
- The recorded `apt-get` answers stay in `internal/farmserve/testdata/apt-get`.
  `farmkit.AptRecordingsDir` resolves that directory from the module root.
- The stand-in's program is now written with mode `0700` instead of `0755`.
  A server reaches it when it runs as the test's user, or as root of a user namespace that maps root to that user.
- The root-mode test's provision installs nothing, so the .NET fixture run finds only the libraries the machine already holds.
  On a machine without the ICU libraries, this test does not get them from provisioning.

## Merge danger

**Door:** two-way
**Blast radius:** tests
