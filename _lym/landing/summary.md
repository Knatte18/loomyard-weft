# lymbin: skip a root-mode farm start under no_new_privs

A farm run starts the test process with `no_new_privs` and a seccomp filter.
Under `no_new_privs` the kernel ignores the setuid bit of `newuidmap` and `newgidmap`, so their write to `uid_map` gets `EPERM`.
`TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` therefore failed on septim's farm runs with
`newuidmap: write to uid_map failed: Operation not permitted`, although septim's subordinate-id and setuid setup is right.

`lymbin.StartRootFarm` already skips on a host that lacks the map programs or grants no subordinate range.
It now also skips when the calling thread runs under `no_new_privs`.
The test still runs where setuid helpers work, such as a local run, and skips inside a farm run.

## Design decisions

- The check reads the flag with `prctl(PR_GET_NO_NEW_PRIVS)` on the calling thread, not `NoNewPrivs` in `/proc/self/status`.
  The flag is per thread, and the thread that forks the map programs is the one whose flag the kernel applies.
- A failed read of the flag fails the test rather than skipping it, like the other unexpected host errors in `StartRootFarm`.
- The skip message names `no_new_privs`, which tells this skip from the skips of a host that lacks the map programs.
- `TestStartRootFarm_SkipsUnderNoNewPrivs` in `internal/testkit/lymbin` covers the skip.
  It sets `no_new_privs` on a locked OS thread inside a subtest, so the flag ends with that goroutine's thread and the rest of the package keeps its privileges.
  It checks both that the subtest skipped and the exact skip message.
- The doc comments of `StartRootFarm` and of the root-mode dotnet farm test name the new skip.

## To check by hand

The farm-side outcome was not run here: the root-mode dotnet test should now report a skip on septim's farm run and still pass on a local run.

## Merge danger

**Door:** two-way
**Blast radius:** lymbin
