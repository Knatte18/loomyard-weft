## Goal

The caller provisions the farm: its Go distribution and the OS packages a tier run needs

Takes: farm-core-connect's hello and connection, farm-tier-run's grant path, farm-start-probes' readers and recordings. D8 whole: the hello's Go version, git and tmux lines and packages; the caller's GOROOT sent once with every link resolved and kept in the Go directory by version; the caller naming gcc, git, tmux and jq for loomyard; the install through the installer seam before any grant, with apt-get update and the install argv and environment D8 gives, the 300 s lock bound as a named constant and the update retried every 5 s while a lock is held; the package-name rule; a failed install marking the farm down for that caller. The apt-get stand-in and its tier1 contract test as the Constraints give them. The root apt-get recordings must be committed under internal/farmserve/testdata/apt-get/ before this part's run writes the D8 tests; a run that finds them missing asks its parent for them, as the Auto-mode assumptions say.
Delivers: A farm on a fresh base distro brought to the caller's exact Go version and the tier run's OS packages with no hand install.
Exports: the installer seam and the provisioning state in the hello.

## Scope

The part changes these packages:

- internal/farmserve (about 800 changed lines)
- internal/farmlisten (about 400 changed lines)
- internal/farmwire (about 100 changed lines)

## Decisions

### D8 — Provisioning from the caller

The farm's hello carries the Go version it holds, its `git --version` and `tmux -V` lines, and the OS packages it has of those the caller names.
When the farm lacks the caller's exact `go env GOVERSION`, the caller sends its own Go distribution (its `GOROOT`) once, with every symbolic link resolved: each link's target content travels in its place.
The server keeps the result in its Go directory (D11) by version.
The caller names the OS packages a tier run of its hub needs: `gcc`, `git`, `tmux` and `jq` for loomyard.
When any is missing, or git or tmux fails `toolfloor.CheckGit` or `toolfloor.CheckTmux`, the server, running as root, installs it from the distro's own package sources before it grants any slot.
The install runs `apt-get update`, then `apt-get -o DPkg::Lock::Timeout=300 install -y --no-install-recommends <packages>`, both with `DEBIAN_FRONTEND=noninteractive`.
A held lock is waited on for at most 300 s, a named constant: the install's option waits on the dpkg lock, and the server runs `apt-get update` again every 5 s while its output names a held lock, within the same bound.
A failed install marks the farm down for that caller with the package and the cause.
Neither toolchain nor package travels from the farm, and no tier run starts an install.

Bound: the server installs only packages the caller names that match `[a-z0-9][a-z0-9+.-]*`, from the distro's configured sources, never a file the caller sends; a Go distribution the caller sends is kept only under the Go directory and named by its version.

Evidence: Septim's WSL2 reached the internet in the measurement, where `go mod download` grew its module cache (`docs/research/gate/septim-gate-measure.md`); the measurement's 52 failures came from a missing `jq`, and Septim's git 2.43 and tmux 3.4 met the floors under Ubuntu 24.04, before its upgrade to 26.04.
On Neve, `go env GOROOT` printed `/usr/lib/go-1.26`, which `dpkg -S /usr/lib/go-1.26/bin/go` names as Ubuntu's `golang-1.26-go`;
`ls -la /usr/lib/go-1.26` shows `api`, `lib`, `misc`, `src` and `test` as relative links into `../../share/go-1.26/`.
`du -sh` prints 77M for it and `du -shL` 264M, and `file -L` prints `statically linked` for `bin/go` and the `compile`, `link`, `cgo` and `vet` tools.

Rationale: the operator decided the caller provisions what a tier run needs, so nothing is installed by hand beyond the base distro (parent decision, 2026-11-29); the caller's binaries of gcc, git or tmux are built against the caller's release, which the farm's need not match, so they are never shipped, while a Go distribution's binaries are statically linked and run on the farm once its links are resolved; a fresh distro's package lists may be empty, and nobody answers a prompt on the farm.

### Added after Discussion (parent, 2026-11-29): Septim recordings for D9, D11 and the stand-ins

Decision: The operator ran, in WSL2 on Septim (user henri, 2026-11-29): grep -E 'drvfs|9p' /proc/mounts; cat /etc/wsl.conf; grep Seccomp /proc/self/status. Output, verbatim: /proc/mounts holds one 9p line and no drvfs line: 'drivers /usr/lib/wsl/drivers 9p ro,nosuid,nodev,noatime,aname=drivers;fmask=222;dmask=222,cache=5,access=client,msize=65536,trans=fd,rfd=8,wfd=8 0 0'. /etc/wsl.conf: '[boot] systemd=true / [user] default=henri / [automount] enabled=false / [interop] enabled=false appendWindowsPath=false' (one key per line in the file). /proc/self/status: 'Seccomp: 0' and 'Seccomp_filters: 0', so Septim's WSL2 kernel has seccomp. These are the recordings the stand-ins read; no Windows-drive drvfs line exists on Septim, since automount is off, so a drvfs recording is not needed while D19 keeps automount off.

Rationale: Replaces the Auto-mode assumption that the operator records these on Septim before the implementation run, and settles the unverified seccomp premise of D9 and D11.

### Added after Discussion (parent, 2026-11-29): Septim runs Ubuntu 26.04

Decision: Septim's WSL2 distribution is Ubuntu 26.04.1 LTS (resolute) from 2026-11-29, kernel 6.6.87.2-microsoft-standard-WSL2; the farm's setup and its apt answers target 26.04.

Rationale: The operator upgraded Septim from 24.04.5 after the earlier recordings; the kernel is unchanged, so the seccomp and mount recordings stand.

### Added after Discussion (parent, 2026-12-01): Proceed without the root apt-get recordings

Decision: No recordings from Septim are coming in this run. Do not hand-write apt-get answers. Write the D8 tests only where they need no recorded apt-get output; leave the update, held-lock and install answers, and the held-lock retry, to the D21 trial on Septim. A separate board note covers recording them later and turning them into tests.

Rationale: Recording needs root on Septim, which only the operator can reach; the run finishes within its record without them, and recorded data is never hand-written.

### Added after Discussion (parent, 2026-12-01): Use the root apt-get recordings from Septim

Decision: The recordings now exist, which replaces the decision to proceed without them. Copy /home/knatte/Code/loomyard-LYMHUB/loomyard/.scratch/apt-get/ verbatim into internal/farmserve/testdata/apt-get/, list them in SOURCES.md with the commands in /home/knatte/Code/loomyard-LYMHUB/loomyard/.scratch/tidy/apt-record.sh (jq and its libraries were purged first so the install is a fresh one), and write the D8 tests from them, the held-lock retry included.

Rationale: The operator gave SSH access to Septim's WSL, so the orch recorded them as root on 2026-12-01.

## Constraints

- Every Go gate build on the farm keeps `-trimpath`, so worktrees at different paths share the farm's build cache, and the hub's tier env (`-p=4`, `GOMAXPROCS=4`) applies unchanged.
- The green record never leaves the caller's machine (`PATTERN-gate-slot`'s gate carry); a farm pass is recorded by the caller.
- Long-lived loops in the server and listener wake at most once a second and back off while idle (`PATTERN-daemon-wakeups`); their files join the declared list.
- Every spawn is logged and waited on; the listener registers in `internal/runproc`; the lym binary is named through `selfexec.LymBinary`, and the caller finds `lymfarm` beside it (`PATTERN-child-processes`).
- `lymfarm` is a program of its own, not a `lym` CLI module, so it mounts no cobra subtree under `cmd/lym/main.go`; `PATTERN-cli-cobra` names it as the one other program.
- Paths of the RAM root, the install directory, the Go directory, the token file, the hub's farm directory of kept `lymfarm` binaries and the listener socket are named only in `internal/lymdirs` (`PATTERN-lym-files`).
- Git on the caller and the runner's `git init` go through `internal/gitexec` and `internal/gitrepo` (`PATTERN-gitrepo-client-boundary`).
- New keys are classified in the gate module's `ConfigSpec` (`PATTERN-config-layers`).
- The server and listener are repository modules, so tests drive both for real on one machine (`PATTERN-test-stand-ins`).
  The server has a non-root mode, selected by a test-only option, that skips the run-user creation and the uid drop.
  A test starts every non-root server, directly or through the start script, in an unprivileged user and mount namespace mapped to the test's uid, through the `CLONE_NEWUSER` and `CLONE_NEWNS` clone flags, where the server mounts the RAM root's tmpfs for real at a directory the test names.
  A test that kills a server and starts another starts both as children of one helper process it starts in that namespace, so the killed server's tmpfs stays mounted for the next start.
  In that mode the server starts the runner in a further unprivileged user namespace nested in its own and mapped to the same uid, with D11's network, PID and mount namespaces, and keeps its install directory and probe paths in directories the test names.
  That the nested user namespace starts inside the server's is unverified.
  When it is refused, the runner makes D11's network, PID and mount namespaces in the server's user namespace instead, as it does as root in production, a run's commands keep that namespace's capabilities, and the implementation run reports the fallback to its parent.
  Before the runner's mount steps it bind-mounts a test directory at a path the probes' injected set names for the read-only remount, standing in for a second disk mount.
  The start script reads its install directory from the pairing, so a test runs it without the `wsl` prefix, in that namespace, against a directory the test names.
  On Neve (Linux 7.0, `kernel.apparmor_restrict_unprivileged_userns = 0`), `unshare -Urnpf --mount-proc sh -c 'ip link set lo up && ...'` runs unprivileged: the shell sees itself as pid 1, loopback is `UP`, and the fresh `/proc` lists only the namespace's processes.
  Inside `unshare -Urm` on Neve, a tmpfs mounted with `size=10m`, and a remount below its use was refused (reproduced in review).
  Left untested in that mode, each behind one seam: the run-user creation and the uid drop (the privilege seam), and `apt-get` (the installer seam, which a test replaces with a recorded stand-in).
- Every stand-in for an outside thing answers recordings only, each naming its source, date and version beside it, and is held to them by a contract test (`PATTERN-test-stand-ins`);
  a test may cut a recording to some of its lines, never rewrite one:
  - `apt-get`: its answers are recorded from the real tool.
    A `tier1` contract test runs the real `apt-get update` unprivileged inside a user and mount namespace, with `Dir::State`, `Dir::State::status`, `Dir::Cache` and the source list redirected into a test directory, a `file:` source the test writes and `APT::Sandbox::User=root`.
    It compares the exit code and whether the output names a held lock with the update answer's recording; on Neve such a run exited 0 inside `unshare -Urm` (reproduced in review).
    The same test runs the real `apt-get -s install` of a package the sources lack and compares its exit code and the package it names with that answer's recording.
    The operator records every answer as root on Septim before the implementation run (Open risks); the install and held-lock answers need root, which no gate test has, so the D21 trial compares them again.
  - The swap, mount-table and `wsl.conf` contents behind D9's injected probe paths: recorded lines only, never hand-written ones.
    Neve's `/proc/swaps` and `/proc/mounts` are recorded on Neve, and Septim's `9p` line and `wsl.conf` are the operator's recordings in the added Septim entry.
    A `wsl.conf` lacking `[interop] enabled=false` is a missing file, as on Neve, and a swap list with no swap is Neve's `/proc/swaps` cut to its header line.
    A `tier0` test runs the production reader over every recording.
    A `tier1` contract test runs the production reader over this host's real `/proc/swaps` and `/proc/mounts` and checks that the fields it reads, a swap entry's file name and a mount's source, mount point and type, are found where the recordings have them;
    it requires no equal swap presence, type or source, and on a host with no swap, such as a Septim set up as D19 says, it checks the header line alone.
  - Septim holds no Windows-drive mount line while D19 keeps automount off, so none is recorded, and D9's drive-mount refusal is left untested.
  The private remount of the runner's mount namespace is also left untested there: a mount namespace made inside a user namespace turns the copied shared mounts slave, so a missing remount propagates nothing in that mode.
  Apart from those, only the Windows side is untested.
- A tier run on the farm holds a farm lease from `internal/gateslot`, so `PATTERN-gate-slot`'s rule that a gate test runs in held gateslot slots holds unchanged; its slot count now holds per machine.

## Auto-mode assumptions

- The farm's machine name comes from `internal/machinename` inside WSL2.
- The operator records the root `apt-get` update, install and held-lock answers on Septim before the implementation run (Open risks).
  An implementation run that finds them missing asks its parent for them before it writes the D8 tests that read them.

## Open risks

- The installer stand-in's update, install and held-lock answers are recorded as root on Septim's Ubuntu 26.04, and the parent must ask the operator for them before the implementation run.
  As root in WSL2 on Septim, on a distro that lacks `jq`, the operator records in this order, each as `<command> >stdout 2>stderr; echo $? >exit` in a directory of its own:
  the update answer, `apt-get update`;
  the held-lock answers, `apt-get update` and `DEBIAN_FRONTEND=noninteractive apt-get -o DPkg::Lock::Timeout=0 install -y --no-install-recommends jq`, while a second root shell holds the locks through `apt-get -o 'APT::Update::Pre-Invoke::=sleep 120' update` and then `apt-get -o 'DPkg::Pre-Invoke::=sleep 120' install --reinstall -y base-files`;
  and the install answer, the same install command with `DPkg::Lock::Timeout=300`.
  That those hooks run while apt holds its locks is unverified: an answer whose output names no held lock is no held-lock answer, and without one D8's held-lock retry is left to the D21 trial.
  Beside the answers go the outputs of `apt-get --version | head -1`, `grep VERSION= /etc/os-release`, `uname -r`, `date -u` and `cat /etc/wsl.conf`, the last so the `wsl.conf` recording holds the file's own lines.
  The operator pastes each file to the parent, as for the added Septim entry, and the parent commits them verbatim under `internal/farmserve/testdata/apt-get/` (new) on the task branch.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - apt-get-simulate-install-contract-unbuilt (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D8: a `tier0` test pins the provisioning rule over hello values (Go version exact, missing packages, git and tmux floors), the package-name rule and the rendered `apt-get` argv and environment; a `tier1` test shows a missing Go version is sent and used by the next run, including a `GOROOT` whose `src` is a relative link to a directory outside it, and that a missing package is installed through the installer seam's recorded stand-in before any grant.
- Stand-ins: a `tier0` test runs the production readers over every recording of `/proc/swaps`, `/proc/mounts`, `wsl.conf` and `apt-get`;
  a `tier1` contract test runs the production readers over this host's real `/proc/swaps` and `/proc/mounts` and finds the fields they read where the recordings have them;
  a `tier1` contract test runs the real `apt-get update`, unprivileged in a user and mount namespace against a `file:` source, and the real `apt-get -s install` of a package the sources lack, and compares each one's exit code and the output the installer reads with its recording.
