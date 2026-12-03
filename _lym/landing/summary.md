# Record-seed resume test runs its verbs with a logged-in Claude account

`TestRecordSeedStuck_ResumeRunsDiscussion/ReseededJacquard` failed on a host with no Claude account:
`lym loom resume` answered "a Go driver was spawned" where the test wants "the run is already running".

## Cause

The test ran its `lym` verbs in the home of the machine running it.
Discussion-Write's Claude launch runs on `auto` and needs a registered account with a login.
On a host whose `HOME` holds no account, the launch failed at once with
"no account the hub's letters map to holds a login on this machine".
The run's state became `failed` and the driver that `start` spawned handed the run back and exited.
`resume` then read a halted run with no live driver and no held lock, and spawned a new driver, as it should.
None of the three reads in `resume` is wrong: the run had stopped before `resume` read it.
On a host with a logged-in account the launch holds Discussion-Write running, so the test passed there.

## Change

The test's verbs now run with `loggedInAccountEnv`, a fresh `HOME` and `XDG_STATE_HOME` holding account 1 with a login,
as the driver-strand smoke test already does.
The detached driver inherits that environment, so the launch no longer depends on the host's account registry.
No production code changes.

## Design decisions

- The fix is in the test, not in `resume`: `resume` answered correctly for the state the run was in.
- No test fails on the old code on a host with logged-in accounts, since the defect lies in the test's dependence on that host's registry.
  The changed test is the regression check, and it fails on the old code only on a host without an account.

## Verification

On the host without an account, the test failed 3 of 3 before the change and passed 3 of 3 after it (`-count=3`).

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
