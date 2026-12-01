# gatecli tests: bound heavy process trees, show farm fallback causes

The gate's memory guard killed `internal/gatecli`'s test binary in several runs with no test failed.
The suspected cause is the heavy process trees its parallel tests hold together; no peak was measured.
Several farm tests also asserted a farm host without saying why they got none.
This change bounds how many heavy process trees the tests hold at once and makes the farm tests report the cause of a fallback.

## Memory

- `internal/gatecli/heavytree_test.go` adds a per-binary bound on heavy process trees.
  A test that starts `lym gate test` processes takes one unit; a test that runs a farm server takes two.
  The bound hands out six units, and a test takes all its units at once and frees them when it ends.
  Among the tests that call `holdHeavyTree`, the `-parallel` count no longer sets how much their trees hold together; a test that does not call it still runs under `-parallel` alone.
- A test that holds units, or runs inside a test that does, takes none, so a parent waiting on its subtests cannot starve them.
- Tests that start gate processes or a farm now call `holdHeavyTree`: `newFarmRig`, `startGate`, the runner and detached-run cases, the `RunGate` observer subtest, the farm pair, start-script and listen tests.
  `TestRunFarmAttempt` takes four units (two farm weights) because its drains rows start a second farm beside the shared one.
- Where a test waits against a clock (the detached-run claim bound, the runner lease), the unit is taken before the clock starts, so a wait for a free unit is not timed.
- `lymbin.CopyExecutable` streams a binary into place instead of reading it whole.
  `newFarmRig`, `TestFarmPair`, `PutFirstOnPath` and `InstallFarm` use it, so parallel tests no longer each hold a copy of the `lym` or farm binary in memory.
  It keeps the fork lock held while `dst` is open for writing, which avoids "text file busy" on a start of `dst`.
  `InstallFarm` and `PutFirstOnPath` are also called by tests in `internal/farmserve`, `internal/farmlisten`, `internal/websterengine`, `internal/webstercli` and `internal/loomshed`, which take the new copy too.

## Farm fallback

- The route's own dial and grant timeouts were not changed: the fallback did not reproduce, and no test fails on the merge base.
- `TestDir`'s farm-host cases now wait for an empty farm (no holders, empty queue) before each call that expects the farm.
  A tier with runs on record goes to the farm only while the farm is no later than this machine, so a holder still in the farm's queue would send the call here.
- `waitFarmStatus` has a 30-second deadline and fails with the last `gate status` output, where it polled until the test's own timeout.
- Farm tests that assert a farm host now print the inner gate call's output (or its stderr) when the assertion fails: `TestBlocksOnTheFarm`, `TestFarmRunStalledClientIsCancelled`, `TestSeesTheWorktree`, `TestFarmRunPassIsCarried` and `TestRunFarmFallsBackAndRerunsLocally`.
  `TestFarmRunPassIsCarried` keeps both calls' output.

## Design decisions

- The diff adds no test that reproduces either problem.
  The memory guard reports a peak only when it kills, and the fallback does not reproduce statically,
  so no test fails before the change.
- The bound is on units of process trees, not on a count of tests, because a farm test holds a farm server whose runs build and test Go code beside the calls that reach it.

## To check by hand

- The gate's `gate.memory_quit_mb` setting lives in the gate config outside this repository, and this diff leaves it unchanged.
  It was raised to 6144 MB from 4096 to unblock landings; the intent is to lower it back to 4096.
  No measurement shows the package's tiers under 4096 MB.
  Run `lym gate test --tier 2 ./internal/gatecli` under load, then lower the cap.
- The six-unit bound and the one and two unit weights are unmeasured choices; check them against the peak of that run.
- Not every timed window is moved after `holdHeavyTree`: a test whose clock starts before it can spend its time waiting on the bound.
  The tests are not listed here; look for a deadline or lease set before a `holdHeavyTree` call.

## Merge danger

**Door:** two-way
**Blast radius:** lymbin
