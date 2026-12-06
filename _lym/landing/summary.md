# farmserve: give each runner owned copies of ssh's included config files

A farm run's `ssh -G` failed with `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`.
`TestFarmPair` hit it on the farm septim and passed with `--host local`.
The file is root-owned and mode 0644 on the host, so nothing is wrong with it there.

A runner lives in its own user namespace, where a file of an unmapped uid, root's among them, reads as owned by the overflow uid.
ssh refuses an included config file whose owner is neither root nor the running user.
`TestFarmPair` is the test seen failing; any farm-run test that calls ssh would meet the same refusal.
`internal/gatecli/farmssh.go` runs `ssh -G -- <destination>` in production code, and `-G` reads the system config.
A test-side `-F none` would change what that verb checks, so the fix is in the runner's mount steps.

## What changes

- `farmserve.MountSteps` gains `OwnedCopies`, a list of directories.
  `PrepareRunNamespace` covers each one that exists with a tmpfs holding a copy of every regular file in it, links followed.
  The copies belong to the runner's user and keep their file's bytes and permission bits; the tmpfs keeps the directory's mode.
  An entry that cannot be stated, is no regular file, or cannot be read is logged and left out.
  A directory that does not exist is left alone.
- The copy tmpfs is remounted read-only with the other mounts, so a run cannot write into it.
  `readOnlyRemounts` treats a mount that `OwnedCopies` names like one that `ReadOnly` names.
- `DefaultMountSteps` copies `/etc/ssh/ssh_config.d`, the directory whose files ssh's system config includes.
  A run's ssh then reads that config as the host's does.
- The runner re-exec carries the setting as an `-owned-copy` flag.
  `lymfarm serve` takes `-test-owned-copy <dir>`, repeatable, to replace the default directories; they are none without it.
- `maskSize` now sizes each copy tmpfs as well as each masked one.

## Design decisions

- The fix sits in the sandbox rather than in each test, because any repository whose farm-run tests call ssh meets the same refusal.
- The copies are made inside the runner's namespace, as the run's user, so ssh's owner check passes without mapping host root.
- Only `/etc/ssh/ssh_config.d`, the directory of included files, is copied.
  Whether ssh also refuses `/etc/ssh/ssh_config` itself in the runner's namespace is unverified, so it is not copied.
- The blast radius is `farmserve`; the other touched code follows it.
  `cmd/lymfarm` gains the `-test-owned-copy` flag, and the `farmwire` guard test `TestFarmRunRoute` now fails
  if the default copies drop `/etc/ssh/ssh_config.d`.

## To check

- The default copy of `/etc/ssh/ssh_config.d` is not exercised by a test that starts a runner with `DefaultMountSteps`.
  `TestRunnerNamespacesAndMounts` passes `-test-owned-copy` for a root-owned directory it finds on the host, and `TestFarmRunRoute`
  only asserts that the default list names `/etc/ssh/ssh_config.d`.
  Run `TestFarmPair` on the farm septim to confirm the end-to-end fix; it was not run on a farm here.
- `TestRunnerNamespacesAndMounts` skips its copy check where none of `/etc/ssh/ssh_config.d`, `/etc/default` and `/etc/profile.d`
  holds a root-owned file it can read.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
