# Keep the broker smoke test's caller calls from racing the 3 s cap

`TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `internal/creelcli` failed under a load average of 83:
a tented `reed remove` through the strand broker got no answer within 3 s.
The caller strand ran every tented call under the hub's 3 s keep-warm cap, which also bounds each broker answer and join,
so any host answer slowed past 3 s failed the call.

The caller's role now takes the 30 s loaded cap (`brokerLoadedCap`), the cap the test already gives the writer, merge and driver roles.
It drops to the 3 s cap only around the three starts that assert a call ends at its cap:
the start with no daemon, the first start and its joining second start, and the second output file's start.
A new helper, `callerCap`, sets the caller role's cap in the hub's claude config.

## Design decisions

- A tented call reads its cap as it starts, so the cap changes only while no call of the caller runs.
  For that, step 3's joining second start now runs before the listing that names the run, and its output is checked against the run ID afterwards.
- The test takes as long as before on an idle machine: the steps that wait out the cap still wait 3 s.
- No test fails on the merge base: the failure needs host load no test can make on demand.
  The changed test itself passing under a loaded full-tree run is the proof.

## To check by hand

- Run the package's tests in a whole-tree run under heavy load (a high `-p` on a busy host) and confirm this test passes.

## Merge danger

**Door:** two-way
**Blast radius:** `creelcli`
