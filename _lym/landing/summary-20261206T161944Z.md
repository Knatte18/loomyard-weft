# Farm runner: copy ssh's included config files, owned by the run's user

A farm runner sits in a user namespace of its own, which maps only the server's uid and gid.
In that namespace every root-owned file reads as owned by the overflow uid.
ssh checks the owner of each file its system config includes and accepts only root or its own user,
so `ssh -G` in a farm run exited 255 with `Bad owner or permissions on /etc/ssh/ssh_config.d/...`.
`TestFarmPair` in `internal/gatecli` failed on the farm for this reason and passed locally.
An unprivileged server cannot map host root into the runner's namespace, so the fix lives in the runner's mount steps.

## Changes

- `MountSteps` gains `OwnedCopies`: directories each covered by a tmpfs of copies of their regular files, which the runner's user owns.
  Each copy keeps its file's bytes and permission bits, links followed; the tmpfs keeps the directory's mode.
  An entry that is no regular file the runner can read is left out, and a directory that does not exist is left alone.
- `PrepareRunNamespace` lays the copies after the masks, and the copied directories are remounted read-only beside the other named mounts.
- `DefaultMountSteps` copies `/etc/ssh/ssh_config.d`, so a run's ssh reads the same system config as the host's ssh does.
- The runner mode takes `-owned-copy <dir>`, and the serve mode's test-only `-test-owned-copy <dir>` replaces the default list in test servers.
- The package doc of `internal/farmserve` and the command doc of `cmd/lymfarm` describe the new step and flag.

## Design decisions

- The copy happens in the farm sandbox rather than in each test: `internal/gatecli/farmssh.go` runs `ssh -G` in production code,
  and a test-side `-F none` would change what the verb checks.
- Only the included directory is copied: ssh checks the owner of included files, never that of `/etc/ssh/ssh_config` itself.
- A copied file reads as owned by the run's user even if its host owner was another non-root user;
  the runner's namespace cannot tell those owners from root, since all read as the overflow uid.

## Tests

- `TestReadOnlyRemounts` gains a row: a tmpfs an owned copy names is remounted read-only.
- `TestRunnerNamespacesAndMounts` passes a root-owned host directory as an owned copy and checks, inside the runner,
  that a root-owned file there reads as owned by the run's uid, has the host file's SHA-256, and refuses a write.
  Without the fix that file reads as owned by the overflow uid.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
