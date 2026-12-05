# Root-mode .NET farm test fails on septim: newuidmap may not write uid_map

`farm-rootmode-uidmap-refused` · Task · bug, farm, gate, testkit, dotnet · running · Code-Burler-Review

## Seen (2026-12-05, board tidy upkeep run)

`lym gate test --gate upkeep` failed one test in guard tier2 on the farm machine septim:
`TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` in `internal/gatecli/farmdotnetrootmode_integration_linux_test.go`.

```
farmdotnetrootmode_integration_linux_test.go:76: lymbin: [newuidmap 587 0 999 1 1 100000 65536]: exit status 1
    newuidmap: write to uid_map failed: Operation not permitted
farmrun_integration_linux_test.go:249: farm server stderr:
```

Gate log on Neve: `20261205T101006Z-tier2-34991.log`.
The log `20261204T131533Z-tier2-546919.log` holds the same two `newuidmap` lines for this test.

## Other runs

- `20261204T114804Z-tier2-1594278.log` shows the test passing.
- `20261204T114948Z-tier2-1672587.log` shows a farm run skipping it because `newuidmap` was not on `PATH`.
- `20261205T112859Z-tier2-1468289.log` shows it passing on Neve, in an upkeep run whose guard tier2 stayed local because no farm listener was running.
  That run does not retest septim.
- `20261205T120436Z-tier2-1937175.log` shows it failing again on septim with the same `newuidmap` refusal, in a board tidy upkeep run.
- `20261205T135802Z-tier2-3297540.log` shows it failing again on septim with the same `newuidmap` refusal, in a later board tidy upkeep run.
- `20261205T143702Z-tier2-3893252.log` shows it failing again on septim with the same `newuidmap` refusal, in the board tidy upkeep run of `20261205T143201Z`.

## Cause (orch, 2026-12-05, read on septim)

Septim's setup is right: `lymfarm-run` (uid 999) holds `100000:65536` in `/etc/subuid` and `/etc/subgid`,
`newuidmap` and `newgidmap` are setuid root, and the WSL2 kernel has no AppArmor user-namespace restriction.
The farm's own `lymfarm run` sets `no_new_privs` and a seccomp filter before the test process starts
(`/proc/<pid>/status` of every `lymfarm run` shows `NoNewPrivs: 1`, `Seccomp: 2`).
Under `no_new_privs` the kernel ignores `newuidmap`'s setuid bit, so its write to `uid_map` gets `EPERM`.
A root-mode farm test can therefore never pass inside a farm run, whatever the farm machine's settings.

## Work

`lymbin.StartRootFarm` (`internal/testkit/lymbin/farm_linux.go`) skips the test on a host that lacks `newuidmap` or grants no subordinate range.
Make it also skip, with that reason, when its own process runs under `no_new_privs` (`NoNewPrivs: 1` in `/proc/self/status`),
so the test runs where setuid helpers work, such as a local run on Neve, and skips inside a farm run.
