# Run the tests the farm skips beside the farm run, one subtest at a time, and take the typing study out of the landing gate

`farm-skips-run-beside-farm` · Task · enhancement, gate, farm · draft

Depends on: [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md)

## Goal

A gate call placed on the farm no longer waits for the farm to finish before it runs, on this machine, the tests the farm skips for a program or host capability it lacks.
And `TestTypingLag` leaves the landing gate.

## What was seen

On 2026-12-23 the farm Septim skipped 30 tests of tier 2 in each landing gate, most of them for the missing systemd user manager.
`runSkippedHere` in `internal/gatecli/farmroute.go` starts them only after the farm attempt has passed and its lease is released.
In three landing gates, 40 to 56 seconds passed between the end of the farm part and the start of tier 4, out of 139 to 169 seconds in all.
The two of them whose logs were read spent most of that in `internal/gatecli`: 31 and 34 seconds.

Two causes:

1. The local part runs after the farm part, although nearly the same tests are skipped every time.
2. `skippedTestsRun` cuts each skipped test's name at the first `/`, so one skipped subtest reruns its whole top-level test.
   `TestPeerLinkFlows`, `TestFarmWorktreeFlowsOnOneLiveFarm` and `TestStrandLifecycle_RealTmux` rerun whole for one subtest each.

## The change

- Start the tests this farm is expected to skip beside the farm attempt, in slots of this machine.
  Take the expected list from what the same farm skipped in its last passing run of the tier, or from a better source found in the code.
- Select the skipped subtest alone where the runner can, and keep today's whole-test selection for a runner that cannot.
- The rules of today's result stay:
  - every test the farm skips runs on this machine before the call passes, so one the list missed runs afterwards as today;
  - an expected test the farm did run leaves no doubt about its verdict: a failure on either machine fails the call;
  - a farm attempt that fails, falls back or is cancelled ends the local part, and leaves no process and no held slot;
  - a full pool on this machine never delays the farm part: the local part then waits for its slots as today;
  - the counts, the `skipped_rerun` record and the report stay correct, with no test counted twice.
- `failOnCarriedToolSkips`, `failOnUnmovedToolSkips` and the rerun on a peer keep their behavior.

## The typing measurement

`TestTypingLag` in `docs/research/reed/typing-lag` measures for a study and takes about 40 seconds.
Take it out of the `finalize` gate through its `//lym:only` line or its tier, whichever the gate's rules allow, so that no whole-tree gate runs it.
It still runs by hand, and its doc comment and the study's report say how.

## Check

Show from the gate records of a call placed on the farm that the local part starts before the farm part ends,
and how many tests and test binaries it starts, before and after.
Set no limit in seconds in a test.
