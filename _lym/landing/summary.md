# Serve farm peers as the operator's own user, each peer's runs apart

This adds the server side of serving peers from a machine without a farm user, as the operator's own user,
with no root step of its own.
No sender can be linked to such a server yet, so no peer's run reaches it.
Each peer's runs there get a subordinate user id and an empty directory over the operator's home,
so a run reads no key, login or repository there.

In both serving modes, a peer's runs, caches, tree stores and kept builds now lie in directories of that peer's own,
as its pairings already did, and a run sees no other run or peer.

**Existing farms lose their caches once.**
The first start of this build removes the shared caches and every peer's tree stores and kept builds from the RAM root,
so the first runs fill them again.

## What changes

- **Per-peer directories.** The RAM root holds `peers/<peer>/` with that peer's run directories, tree stores and kept builds.
  It holds the peer's caches too, except in own-user mode, where they lie in `stores/<peer>/` in the install directory.
  A runner lays an empty directory over the RAM root and binds in its own run and its peer's caches alone.
  The run still finds itself at `/srv/lf/<run>`, so socket paths stay short.
- **Revoked peers.** A server start removes the pairings and directories of each peer the policy no longer approves.
  A missing or unreadable policy removes nothing.
- **`lym farm serve -own-user`** starts the server in user and mount namespaces of its own, mapped through `newuidmap` and `newgidmap`.
  Its install directory and toolchains lie under the per-user state directory.
- **`lym machine start`** starts that server while `lym peer serve on --own-user` is in force, and leaves a running one alone.
  A server that cannot start is reported in the result and does not fail the command.
- **A machine that cannot confine a run serves no peer.**
  The start probe starts a real runner with the subordinate id, the masks and the RAM root.
  Its refusal names the kernel settings, `/etc/subuid`, `/etc/subgid` and the `uidmap` package.
- **Releases.** An own-user server installs a pushed release through `lymrelease.Install`, under the lock every install on the machine takes.
  It restarts on the new `lym` once its runs have ended.
  It trusts the key its machine trusts, and ignores a caller's request to change it.

## Design decisions

- Each peer has one subordinate id, shared by its runs, since they share its caches.
  The owner of the cache directory is the only record of that id.
- In own-user mode the caches lie on disk in the install directory, so they survive a restart.
  Run directories, tree stores and kept builds stay in the RAM root.
- A peer's runs write its caches, so a planted link could lead the server to the operator's files.
  The server therefore lists, fills and trims those caches on a thread that holds the peer's id and no capability.
- The server also copies run trees, which a run writes.
  A copy takes regular files, directories and links as links, and leaves out the top-level `.git`, in both modes.
  In own-user mode an emptied run directory is made anew, so a directory handle an earlier run passed on reaches no later run.
- A runner in own-user mode gets only `PATH` from the server's environment, because a run can read its runner's environment.
- Every runner now starts its commands with an empty session keyring, in both modes.
- A mount the runner's user cannot reach is skipped instead of failing the start.
  The run has the same user and fewer rights, so it cannot reach that mount either.
- The store of prebuilt binaries moved one level down, to `prebuilt/store`, so that its lock lies inside the directory runs share.
- The toolchain directories stay shared between peers in both modes.

## Not included

- Nothing links an own-user server to a sender yet.
  It serves the pairings already stored in its install directory, and no command stores one there.
- The other start probes apply unchanged.
  A machine with swap on, or without `[interop] enabled=false` in `/etc/wsl.conf`, is refused in own-user mode too.

## To check by hand

- `docs/gate-farm.md`, the paragraph on the dependency kinds: it places each peer's caches under that peer's directory.
  Check it against both serving modes.
- `internal/farmserve/ramroot.go`, `peers` and `makePeer`: a peer with no usable subordinate id is left out with a warning,
  so its caches go untrimmed and the other peers' are still trimmed.
  `makePeer` makes anew an empty cache directory that the server's own user still owns, which no test covers.
- `internal/farmserve/ownuser_linux.go`, `MountOwnUser`: the RAM root is mounted whatever the mount table says,
  so a host's own tmpfs at `/srv/lf` does not stand in for it.
  No test covers that host.
- `internal/farmserve/ownrelease.go`, `installRelease`: a machine that already holds a release's `lym`
  records the release if it has no record of it.
  Check that this is right for a `lym` installed by other means.
- `internal/farmserve/buildstore.go`, `copyDir`: no test swaps a file or directory for a link while a copy runs.
- `runIdentity.assume` changes the ids of one thread with raw system calls and clears the process's undumpable mark under `syscall.ForkLock`.
  Check that no path forks a runner between the two.
- The restart after an installed release is tested up to the install.
  No test follows the running server through its exit and into the new binary, or the reaping of children the old image left.
- `TestOwnUserServerConfinesAPeersRun` pins that an own-user run reads no file under the operator's home,
  and no file of mode 0600 of the operator's outside it.
  `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` pins that the start is refused without unprivileged user namespaces,
  without a subordinate range or without `newuidmap`.
  The first skips inside a farm run, and where the host lacks subordinate ids, `newuidmap` or `newgidmap`,
  or sets `no_new_privs`.
  Check that it ran, not skipped, where you rely on it.

## Merge danger

**Door:** one-way
**Blast radius:** farm
