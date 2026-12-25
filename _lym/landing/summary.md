# Fill the farm tests' toolchain directory early and fix a shedverbs race

Two changes to tests, both acting on `docs/research/farm-new-cpu-gate-times.md`.
No production code changes.

**The farm tests of `internal/gatecli` no longer wait for Go to be sent to the shared toolchain directory.**
The farm servers of one test binary share that directory.
It started empty, so the first of them had to receive the whole Go distribution before any run started,
while its test held 4 of the 12 units that bound the package's heavy process trees.
The directory now starts with a link to this machine's Go, under the version the listener would send.
The limit of 12 units and the farm's one-second policy reread are unchanged.

| `internal/gatecli` on Septim | Package time | First farm step of `TestFarmLeaseFlowsOnOneLiveFarm` | What else ran on Septim |
|---|---|---|---|
| Before | 27.6 s | 3.8 s | nothing |
| After, first run | 44.5 s | under 1 s | a full test run of the repository, for the length of the run |
| After, repeated | 24.4 s | 0.1 s | nothing |

The two runs that had the machine to themselves differ by 3.2 s, or 12 %.
That is one run on each side, and the order in which tests get their units varies from run to run,
so the size of the saving is uncertain.
In the table the package ran without the rest of the tree,
so its times do not compare with the 38 s the report gives for it in a run of the whole tree.

**`TestUntilStop_EnvelopeCurrency` in `internal/shedverbs` waits for the loop to end before it looks for the pid file.**
A spawned loop writes its envelope first and removes its pid file after that,
and the waiter returns as soon as it has the envelope.
The test could therefore look in between and find the file, as it did in one of 28 runs of the whole tree.
The loop is right as it is: the waiter leaves the pid file alone while the loop still holds its lock,
and the loop then removes it.
The test waits on the loop's own end, with no sleep.
The cause is read from the code; the failure was not reproduced.

## Design decisions

- `TestFarmWorktreeFlowsOnOneLiveFarm` keeps an empty toolchain directory of its own.
  Its farm is still sent the Go distribution, and its runs pass on the farm only with what was sent.
- The link points at the real installed Go, so nothing stands in for the toolchain.
- The report's status stays `open`: the number of run slots, the limit of 12 units, the policy reread
  and the test that frees a port and binds it again are not acted on.
  Its outcome and its index entry name what is done.
- No test is added or removed.

## To check by hand

- These tests of `internal/gatecli` have not been run on the final commit:
  `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle` and `TestFarmWorktreeFlowsOnOneLiveFarm`.
  Run them with
  `LYM_TEST_TIER=1 go test ./internal/gatecli -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm)$'`.
- The commit that fixes the race in `internal/shedverbs/loopwait_test.go` carries no `Root-Cause:` trailer;
  the trailer stands on another commit of this branch.

## Merge danger

**Door:** two-way
**Blast radius:** tests
