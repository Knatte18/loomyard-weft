# Record-seed resume test runs its verbs with a logged-in Claude account

`TestRecordSeedStuck_ResumeRunsDiscussion/ReseededJacquard` failed on a farm runner, whose `HOME` holds no Claude account:
`lym loom resume` answered "a Go driver was spawned" where the test wants "the run is already running".

## Cause

The test ran its `lym` verbs in the home of the machine running it.
Discussion-Write's Claude launch runs on `auto` and needs a registered account with a login.
With no such account, the launch failed at once with
"no account the hub's letters map to holds a login on this machine".
The run's state became `failed`, and the driver that `start` spawned handed the run back and exited.
`resume` then read a halted run with no live driver and no held lock, and spawned a new driver, as it should.
None of the driver-row, run-lock and driver-lock reads in `resume` is wrong: the run had stopped before them.

## Change

The test's verbs now run with `loggedInAccountEnv`, a fresh `HOME` and `XDG_STATE_HOME` holding account 1 with a login,
as the driver-strand smoke test already does.
The detached driver inherits that environment, so the launch no longer depends on the host's account registry.
The comment on `lymVerbTimeout` is reworded, since `runLymVerb` is no longer the only way a verb runs under that limit.
No production code changes.

## Design decisions

- The fix is in the test, not in `resume`: `resume` answered correctly for the state the run was in.
- No test is added that reaches the defect on a host with logged-in accounts:
  the old test passes there, since the defect is its dependence on that host's account registry.

## Verification

On the farm runner, the test failed 3 of 3 before the change and passed 3 of 3 after it (`-count=3`).

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
