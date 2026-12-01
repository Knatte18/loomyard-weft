# Bound gatecli's heavy test trees; farm tests name why a run stayed local

## Memory of `internal/gatecli`'s test binary

The memory guard counts a Go test binary together with every process it starts.
With `-parallel=12`, the tests of `internal/gatecli` held 4.2 to 9.6 GB together and were killed at a 4096 MB limit.
Those tests start gate helper processes, farm servers with real Go builds, and listeners.
Each farm rig also read the 76 MB `lym` binary and the farm server binary into the test's heap to install them.

- `internal/gatecli/heavytree_test.go` adds one bound per test binary on heavy process trees: six units at once.
  `startGate` takes one unit for its test, and a test that runs a farm server takes two.
  The farm server tests are `newFarmRig`'s, `TestFarmListenAuthenticatesTheFarm` and `TestStartScriptInstallsAndStartsTheServer`.
  A test takes its units all at once and frees them after its own cleanup.
  A test that holds units, or runs inside a test that does, takes none,
  so no parent can hold units its own parallel subtests wait for.
- `lymbin.CopyExecutable` streams a binary to its destination under the fork lock.
  `InstallFarm`, `PutFirstOnPath`, `newFarmRig` and `TestFarmPair` use it instead of reading the binary into memory.

The bound trades wall time for memory: the heavy tests of the package now run at most six units at once instead of twelve.
No peak figure under the bound was taken, since the guard reports a tree's memory only when it kills it.

## Farm tests that fall back to this machine

No defect in the route was found that a test fails on.
The lease request carries no timeout, and the listener start waits up to 30 s, so no short dial or grant bound sends a call here.
The one short bound on the path is the farm connection's 15 s silence limit.
A stall under memory pressure drops the farm, and a call in the redial gap reads "no farm is connected" and runs locally.
That bound is left as it is, since the sighting does not establish it.

- Every farm test that asserts a farm host now prints the inner gate call's output when it gets a local run.
  That output holds the line naming why the run stayed on this machine.
  `TestFarmRunPassIsCarried` prints its first call's output, which ran the tier, beside the second's.
  `TestRunFarmFallsBackAndRerunsLocally` prints its stderr when a farm run's phases differ.
- `TestFarmRunMatchesLocal` waits for an empty farm before each farm call.
  Each call's lease carries an expected run time from the runs on record,
  and the machine choice sends the next call here while the farm still reports that holder.
  The other tests that assert a farm host lease with no expected run time, so the choice ties and picks the farm without a wait.

## Design decisions

- Neither defect has a test that fails before the change: the memory peak depends on parallel load,
  and the fallback did not reproduce.
- Lowering the hub's `gate.memory_quit_mb` back to 4096 is a hub-wide setting outside this change, made after it lands.

## Merge danger

**Door:** two-way
**Blast radius:** tests
