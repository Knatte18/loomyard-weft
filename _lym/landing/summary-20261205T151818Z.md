# Skip a root-mode farm test where no_new_privs is set

`TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` failed whenever it ran inside a farm run:
`newuidmap` reported `write to uid_map failed: Operation not permitted`.
The farm sets `no_new_privs` and a seccomp filter before the test process starts.
Under `no_new_privs` the kernel ignores the setuid bit of `newuidmap` and `newgidmap`,
so their writes to the user namespace's maps fail on every farm machine, whatever its subordinate ranges.

`lymbin.StartRootFarm` already skipped its test on a host that lacks the map programs or grants no subordinate range.
It now also skips when the calling thread runs under `no_new_privs`, naming that cause.
The test still runs where the setuid helpers work, such as a local run, and skips inside a farm run.

## Design decisions

- The check reads the flag with `prctl(PR_GET_NO_NEW_PRIVS)` rather than parsing `NoNewPrivs:` from `/proc/self/status`.
  The flag is per thread, and `/proc/self/status` shows the main thread's;
  `prctl` reports the calling thread, which is the one that starts the map programs.
  Inside a farm run every thread carries the flag, so both reads agree there.
- The check runs first in `StartRootFarm`, before the subordinate ranges are read,
  so the skip names the real cause on a host whose ranges are also missing.

## Tests

`TestStartRootFarm_SkipsUnderNoNewPrivs` in `internal/testkit/lymbin/farm_integration_linux_test.go`
runs a subtest on a locked OS thread that sets `no_new_privs`, then calls `StartRootFarm`, and asserts that the subtest skipped.
The thread stays locked, so it ends with the subtest and the flag never reaches another test.
Before the fix, on a host with `newuidmap` and a subordinate range, the subtest fails on the refused `uid_map` write.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
