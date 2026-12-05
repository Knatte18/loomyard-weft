# Run the gate farm as an unprivileged farm user, never root

## What changes and why

The farm setup authorized the hub machine's SSH key for root on the farm distribution's sshd.
Root in a WSL2 distribution can mount any Windows drive and turn interop back on in `/etc/wsl.conf`,
so that login reached the Windows host's files, and every process on the hub machine that can read the key got it.

The hub now reaches the farm machine only as the unprivileged farm user `lymfarm`, and its key is never authorized for root.
`lymfarm` runs as that user, and everything that needs root happens once on the farm machine, in the operator's setup script.

- `lym gate farm pair --ssh` and `lym gate farm start` take `ssh://lymfarm@<host>:<port>`
  and refuse a destination that logs in as any other user, root above all, naming `ssh://lymfarm@...` as the way forward (`internal/gatecli/farmssh.go`, `pair.go`).
- The setup script (`internal/gatecli/farmdoc.go` and the script it writes) now:
  - installs `openssh-server`, git, tmux, the packages in `gate.farm.packages` and the libraries the farm languages' toolchains load;
  - creates the farm user, `/var/lib/lymfarm` and `/var/lib/lymfarm-toolchains`;
  - adds a 16 GB tmpfs at `/srv/lf` to `/etc/fstab`, owned by the farm user, mounted at every start of the distribution;
  - runs sshd with root login off and authorizes the hub key for the farm user alone, under `restrict`;
  - removes the key an earlier setup authorized for root, stops a root server from an earlier setup and drops its RAM root.
- `lymfarm serve` refuses to start as root: `ProbeMachine` reports it as a failed start probe.
  The server no longer raises its core file limit past a hard limit it cannot raise; a hard limit below 1 ends it with that cause.
- Each run's namespaces come from a user namespace the farm user makes without root,
  so the per-run proc, tmpfs and bind mounts in `internal/farmserve/namespace_linux.go` need none.
  The probe that a runner can make its namespaces now also fails on a distribution that refuses unprivileged user namespaces.
- The farm no longer installs OS packages, stages a root-owned run user or switches run users:
  `apt-get` handling, the run-user flags of `lymfarm run`, the root-mode tests and their `apt-get` fixtures are removed.
  A farm lacking a package serves without it and names it in its log.
- `docs/gate-farm.md` describes the new setup and has a section for moving a root-paired farm to the farm user.
  `PATTERN.md`, `pattern/PATTERN-gate-farm.md`, `pattern/PATTERN-test-isolation.md`, `docs/overview.md` and the package docs follow.

## Design decisions

- The key's `restrict` option stays, but no `from=` is set: the Windows port proxy hands sshd every connection from the host's own address,
  so the hub machine's address never reaches sshd. `docs/gate-farm.md` says so.
- Toolchains move to one directory, `/var/lib/lymfarm-toolchains`; the old per-language directories, their lock files and the old run user stay behind,
  and the migration section tells the operator to remove them as root once every hub has moved.
- No place in start, update or upkeep needed root once the setup script took the RAM root, the install directories and the package installs.

## To check or run by hand

- Moving a farm already paired as root (septim): re-run `lym gate farm pair --ssh ssh://lymfarm@<host>:<port>` from the hub,
  run the new setup script on the farm machine, then `lym gate farm start`.
  The setup script stops the root server, which cuts the runs it holds, and drops its RAM root with the trees, builds and caches in it.
  The script and this migration were not run against a real WSL2 distribution.
- On the farm machine, confirm sshd refuses root login and `ssh lymfarm@<host>` works with the hub key under `restrict`.
- Confirm the distribution's kernel allows unprivileged user namespaces, since the namespace probe now depends on it.

## Merge danger

**Door:** two-way
**Blast radius:** farm
