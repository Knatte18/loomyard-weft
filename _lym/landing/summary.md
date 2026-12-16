# Serve farm peers as the operator's own user, each peer's runs apart

A machine without a farm user can now run its peers' gate runs as the operator's own user, with no root step of its own.
Each peer's runs get a subordinate user id and an empty directory over the operator's home,
so a run reads no key, login or repository there.

In both serving modes, a peer's pairings, runs and caches now lie in directories of that peer's own,
and a run sees no other run or peer.

**Existing farms lose their caches once.**
Caches that peers shared in the RAM root are removed at the first start of this build, so the first runs fill them again.

## What changes

- **Per-peer directories.** The RAM root holds `peers/<peer>/` with that peer's run directories, caches, tree stores and kept builds.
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

- `runIdentity.assume` changes the ids of one thread with raw system calls and clears the process's undumpable mark under `syscall.ForkLock`.
  Check that no path forks a runner between the two.
- The restart after an installed release is tested up to the install.
  No test follows the running server through its exit and into the new binary.
- The confinement test needs subordinate ids and skips where the host has none or sets `no_new_privs`.
  Check that it ran, not skipped, where you rely on it.

## Merge danger

**Door:** one-way
**Blast radius:** farm
