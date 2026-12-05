# Run the gate farm as an unprivileged farm user, never root

The hub used to log in to the farm machine's WSL distribution as root.
Root in a WSL2 distribution can mount any Windows drive with drvfs and turn interop back on,
so every process on the hub's machine that could read the SSH key could reach the Windows host's files.
After this change the hub logs in only as an unprivileged farm user, `lymfarm`, and its key is never authorized for root.

## What changes

**Pairing and start (`internal/gatecli`).**
`lym gate farm pair --ssh` and `lym gate farm start` accept only a destination that `ssh -G` resolves to the user `lymfarm`.
Any other user, root above all, is refused, and the refusal names `ssh://lymfarm@<host>:<port>` as the way forward.
Refusal texts and help that named `ssh://root@...` now name the farm user.

**The setup script.**
`pair` still writes `lymfarm-setup.cmd`, and that script now does every root step of the farm, once, on the farm machine:

- installs `openssh-server`, git, tmux, the packages `gate.farm.packages` names,
  and the system packages of the hub's farm language and of `gate.farm.toolchains` (from the language table);
- creates the user `lymfarm`, `/var/lib/lymfarm` (install directory, 0700) and `/var/lib/lymfarm-toolchains` (toolchain parent);
- adds a tmpfs line for the RAM root `/srv/lf` (16 GB, mode 0700, owned by `lymfarm`) to `/etc/fstab` and mounts it;
- stops a `lymfarm` still running as root and hands its install directory to the farm user;
- writes `PermitRootLogin no`, removes the key an earlier setup authorized for root,
  and authorizes the hub's key for `lymfarm` as `restrict <key> lymfarm`.

The packages are rendered into the script, so `pair` refuses a name that is no Debian package name.
The key carries no `from=`, because the Windows port proxy hands sshd every connection from the Windows host's own address.

**The farm server (`internal/farmserve`, `cmd/lymfarm`).**

- A new start probe refuses to start the server as root.
- Runners always make their network, PID and mount namespaces inside a user namespace of their own, mapped to the server's uid and gid.
  This used to happen only in the test mode.
- The root mode is removed: the run user `lymfarm-run`, `useradd`, the chowns and the `-uid`/`-gid` runner flags.
  The server no longer runs `apt-get` either, since an install needs root.
  A provision that finds a package missing logs it and serves without it, and a git or tmux below lym's floor still refuses.
  `farmwire.ProvisionState.Installed` is gone with the installer.
- The server keeps a tmpfs it finds mounted at the RAM root as it is.
  It mounts one itself only where it may, as test servers do in their own namespaces.
  The old resize on restart is gone, because a server without root cannot change the fstab mount.
- A run's commands now share the server's uid, so two things are added to keep them off the server's own files:
  - every runner masks the install directory, which holds the pairings' tokens, and the RAM root's `trees` and `builds` stores;
    the server creates those stores before any run, so a run cannot create them first;
  - each runner clears its ambient capabilities after its mount steps, so the commands start with no capability and cannot unmount a mask.
- `Options.NonRoot` is renamed `StandIns`, since it now marks only the test-only behaviour:
  stand-in read-only binds and keeping a hard core limit below 1.

**Every other place that needed root.**

- The toolchain parent moves from `/var/lib`, whose lock files needed root, to `/var/lib/lymfarm-toolchains`.
- Package installs, the RAM root mount and the user's directories are now setup-script steps.
- Stopping the server is `kill` as the farm user, and the refusal texts say so.
- The build store, tree store and kept builds live in the farm user's RAM root.
- The farm uses no cgroups.

None of these needed a stop.

**Tests and kits.**
The root-mode harness `lymbin.StartRootFarm`, the root-mode .NET umask test, the apt-get stand-in and its recordings,
and the apt installer tests are removed.

New tests and assertions cover:
- the root refusal (`TestProbeNotRoot`, and a `pair --ssh ssh://root@...` refusal in `TestFarmPair`);
- the runner's masks: a row in `TestRun`, plus an assertion in `TestRunnerNamespacesAndMounts` that a run sees the install directory empty;
- the commands' capabilities: `TestRunnerNamespacesAndMounts` asserts `CapEff` and `CapAmb` are zero;
- the setup script's content and its package list (`TestRenderFarmSetupScript`, `TestFarmSetupPackages`).

**Docs.**
`docs/gate-farm.md` describes the new setup and adds a section on moving a root-paired farm to the farm user.
`docs/overview.md` and `PATTERN-gate-farm` gain the rule that the farm never runs as root.

## Design decisions

- **Only `lymfarm`.** The destination must log in as the farm user, not just as any user other than root,
  because the setup script creates and authorizes that one user.
- **The server no longer installs packages.** A narrow sudo rule for apt-get would still let the hub's key run root code
  through package maintainer scripts, which the "never over the hub's SSH" rule excludes.
  After a change of `gate.farm.packages` or `gate.farm.toolchains`, the operator runs `pair` and then the new script once more.
- **The farm still serves when a package is missing.** It logs the lacking package and serves without it,
  as the test mode did before, so a missing package skips the tests that need it rather than refusing every run.
- **The masks are needed.** Runs and the server now share one uid, so without the masks a run could read the hub tokens in the pairings.
  Without the cleared capabilities, a command could unmount those masks.

## Open risks

- A run can still read and write the server's log in the RAM root and the directories of the other runs in flight.
  The old shared run user could do the same with the run directories.
- Ubuntu releases that restrict unprivileged user namespaces through AppArmor make the namespace start probe fail.
  The refusal names that probe, and the docs name the cause.
- The namespace, RAM-root and pairing integration tests changed here were compile-checked when written, not run.
- The setup script itself is held only by `TestRenderFarmSetupScript`'s content checks. It has not been run on a Windows farm.
  Moving septim is the operator's step after the merge: run the new script there, then pair again from the hub.

## Merge danger

**Door:** two-way
**Blast radius:** farm
