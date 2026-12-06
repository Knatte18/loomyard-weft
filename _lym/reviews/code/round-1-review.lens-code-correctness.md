```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case through the code by hand. I made no tool calls and created no throwaway repository.

**Cases run**

- **`coverWithOwnedCopy`, dir missing** (`/etc/ssh/ssh_config.d` absent): `os.Stat` gives ErrNotExist and it returns nil, with no mount. Correct.
- **`coverWithOwnedCopy`, empty dir**: no files; the tmpfs mounts with the dir's mode and the remount later makes it read-only. Correct.
- **`coverWithOwnedCopy`, a symlink entry to a root-owned 0644 file** (septim's `20-systemd-ssh-proxy.conf`): `os.Stat` follows the link, the file is regular and readable, and the copy is written 0644. Under the nested mapping (`launch_linux.go:26`, the server's uid mapped to itself) the copy is owned by the run's uid, and the commands run as that same uid. ssh's check (owner is 0 or getuid, and mode&022 == 0) passes. Correct.
- **`coverWithOwnedCopy`, umask 022 with a host file of mode 0640**: `WriteFile` creates the copy 0640 & ~022 = 0640, then `Chmod` sets 0640. With a mode such as 0664, the umask would clear a bit and the `Chmod` puts it back. Correct.
- **`coverWithOwnedCopy`, `WriteFile` fails on the second file** (tmpfs full): the error is returned, `PrepareRunNamespace` fails and `RunInit` returns before any command. The half-filled tmpfs is never seen by a command. Correct.
- **`coverWithOwnedCopy`, an entry ssh would read but this process cannot** (mode 0600, root): the entry is silently left out, so ssh in the run never sees it. The host's ssh errors on it instead. See finding 3.
- **`coverWithOwnedCopy`, a subdirectory entry**: it is left out, and the tmpfs hides the original subdirectory. See finding 3.
- **`coverWithOwnedCopy`, dir not listable by the farm user** (mode 0700 root, or EACCES on a parent): `Stat` or `ReadDir` fails, an error is returned, and every run and the start probe fail. See finding 2.
- **`coverWithOwnedCopy`, dir is a symlink, or given with a trailing slash**: the mount lands on the resolved path, and the mount table lists that resolved or cleaned path. The `named` comparison in `readOnlyRemounts` then misses, so the tmpfs stays writable. See finding 1.
- **`coverWithOwnedCopy`, tmpfs mode**: `info.Mode().Perm()` gives 0755 for the default dir. The tmpfs root is owned by the mounting uid, which is the run's uid. Setgid and sticky bits are dropped, which does not matter for ssh. Correct.
- **`PrepareRunNamespace`, owned-copy dir below a mask**: the mask hides the dir, so `Stat` finds nothing and the copy is skipped. If such a dir were somehow mounted, `readOnlyRemounts` would leave it alone as masked. Consistent.
- **`PrepareRunNamespace`, probe mode**: the copy step runs in the probe as well, so a failing copy shows up at server start. Correct.
- **`PrepareRunNamespace`, fallback to the server's user namespace** (`nested=false`): root-owned files read as root, and the copies are owned by the server's uid. Both are accepted by ssh. Correct.
- **`readOnlyRemounts`, a tmpfs entry at an owned-copy target** (`/etc/ssh/ssh_config.d`, tmpfs, rw,nosuid,nodev, last in the table): `named` is true and the entry is neither masked, under /proc nor covered, so it is remounted. `remountFlags` keeps nosuid and nodev. Correct.
- **`readOnlyRemounts`, an owned-copy target that a later mount covers**: it is skipped as covered. Correct.
- **`ParseRunnerArgs` and `modeArgs` round trip** (OwnedCopies `["/etc/ssh/ssh_config.d"]`): `modeArgs` emits `-owned-copy /etc/ssh/ssh_config.d` and `ParseRunnerArgs` appends it back. An empty list emits nothing. Correct.
- **`serveOptions` with `-test-owned-copy dir`**: `testSteps` replaces the defaults in test mode (`main.go:272`). Outside test mode the defaults carry `/etc/ssh/ssh_config.d`. Correct.
- **`rootOwnedFile` in the test**: `unix.Stat` follows links and requires a regular file with uid 0 that this process can read. The copy of that file in the runner is regular, so `stat -c %u` inside reads the copy's owner. Correct.

**Findings**

1. **LOW, design.** Location: `internal/farmserve/namespace_linux.go:134` and `:160`.
   An owned-copy dir given as a symlink, or with a trailing slash, gets a tmpfs on its resolved path. The mount table then names a target that `named` (`slices.Contains(steps.OwnedCopies, entry.Target)`) does not match, so the tmpfs stays writable to the run's user, who owns its root.
   Evidence: `namespace_linux.go:133-134` mounts at `dir` as given, and `:160` compares it as given.

2. **LOW, design.** Location: `internal/farmserve/namespace_linux.go:113-118`.
   When the farm user cannot stat or list `/etc/ssh/ssh_config.d` (EACCES), the error aborts every runner and the start probe, so the whole farm goes down. ssh itself would have taken the Include glob's empty match and carried on. A fix the farm does not need turns into a total outage.
   Evidence: `namespace_linux.go:110-118`, where only ErrNotExist is tolerated.

3. **LOW, design.** Location: `internal/farmserve/namespace_linux.go:124-129`.
   A subdirectory entry, or a regular file that cannot be read, is silently dropped, and the tmpfs then hides the original. ssh in the run reads a different config from the host's ssh without saying so:
   - The host's ssh errors on an unreadable included file; the run's ssh never sees it.
   - A file included from a subdirectory vanishes in the run.

   Evidence: `namespace_linux.go:123-129`, where both `continue`s are silent, with no log line.
