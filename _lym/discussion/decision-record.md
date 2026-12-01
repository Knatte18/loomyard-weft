## Goal

The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs

Takes: farm-tier-run's grant, RAM root and queue report, farm-runner-seccomp-env's GOPROXY and GOSUMDB settings. D13 whole: one GOCACHE in the RAM root shared by every run; the 8192 MB bound over the cache, the prebuilt binaries and the logs; a grant over the bound, or under the free-space floor, holding new grants until active runs end and trimming least recently used files, never a binary in use, to three quarters of the bound; the hold in the farm's queue report; the caller sending the cache/download entries of go.sum modules the farm lacks, after go mod download of those its own cache lacks, and running the tier locally when one still cannot be sent. Of D10 it builds the trim before the free-space answer: when short the server trims, and answers busy while still short.
Delivers: Warm, bounded caches on the farm and module-complete runs with no module source on Septim.
Exports: the trim and the module request in the farm protocol.

## Scope

The part changes these packages:

- internal/farmserve (about 700 changed lines)
- internal/farmlisten (about 250 changed lines)
- internal/gatecli (about 350 changed lines)

## Decisions

### D10 — The tree travels whole into a RAM root, with no checkout

The farm's RAM root is a tmpfs the server mounts at `/srv/lf` with `size=16g`, both named constants in `internal/lymdirs`, sized for Septim's 30 GB with 24 GB given to WSL2 (D19).
A server start that finds a tmpfs already mounted at the RAM root, left by a killed server or by the server before a re-exec (D7), reuses it:
it sets the mount's size again with a remount and never mounts a second tmpfs over it.
A remount the kernel refuses, since the root holds more than the new size, leaves the old size in place and is logged; the start goes on, and D13's trims bring the contents down.
A run gets its own run directory there, with a four-character name, split into `tree`, the worktree the tar unpacks into, whose path the slot grant returns, and siblings for the runner's slot pool, `HOME` and `TMPDIR`.
The runner opens an `internal/lymtemp` root in the run's `tmp` sibling, so a command's `TMPDIR` is a path such as `/srv/lf/<run>/tmp/lym-<uid>/r<4>`:
at most 32 characters for a uid of up to five digits, which leaves the rest of the 108-byte unix socket path limit to a tmux socket a test makes below it.
The caller sends the files git lists as tracked or untracked and not ignored, uncommitted edits included, as one tar stream through a new `internal/gitrepo` helper.
With them go the worktree's `info/exclude` patterns and, when it is set, those of the caller's `core.excludesFile`.
The farm runs `git init` in `tree`, writes both sets of patterns to its `info/exclude` and commits nothing: the repository holds no history or object of the caller's.
When a run ends, is cancelled, loses its connection or its runner crashes, the server ends the run's namespaces (D12), frees the slot once they are empty, and only then deletes the run directory.
Leftovers of a killed server are deleted at server start from that one mount, once the server holds its lock (D2).
Before granting a slot the server checks the RAM root's free space against 4096 MB; when short it trims (D13) and answers busy while still short.

Evidence: a `go build` in a fresh `git init` repository with no commit exits 0 with go1.26.8, and `go version -m` on the result lists `vcs=git` and `vcs.modified=true` and no `vcs.revision`.

Rationale: the entry forbids a checkout and asks for the worktree with uncommitted edits; an empty repository lets the stray-file check diff untracked files as it does locally and lets tests that run `git status` pass, which `TestFailBatch` failed without (`docs/research/gate/septim-gate-bench.md`); the `tree` subdirectory keeps the runner's own files out of the stray-file check, which lists every untracked file under the root; `/dev/shm` defaults to half of WSL2's memory, under the cache bound and the free-space floor together, so the server mounts a root of its own size.

### D13 — Build and module caches stay in RAM, bounded

`GOCACHE` is one directory in the RAM root shared by every run of the farm.
The cache, the prebuilt binaries and the logs share one bound, 8192 MB by default.
When a grant finds them over the bound, or the RAM root's free space under its floor (D10), the server grants no new slot until its active runs end, then removes the least recently used files, never a binary in use, until they are under three quarters of the bound.
`GOMODCACHE` is in the RAM root; the runner sets `GOPROXY` to the file proxy at its `cache/download`, `GOSUMDB` off and `-mod=readonly`.
At grant the caller sends the `cache/download` entries of modules its `go.sum` names that the farm reports missing, from its own module cache.
Before sending, the caller runs `go mod download` for the missing modules its own cache lacks;
a module it still cannot send is a pre-run failure, and the tier runs locally (D17).

Bound: a trim holds new grants back for at most the longest active run, and the farm's queue report carries the hold;
a held call moves local under D15's move margin, or falls back under D17 on a busy answer.

Evidence: Go's module reference (Go 1.26, "Module proxies", serving from a file system) states a module cache's `cache/download` directory serves as a `GOPROXY` through a `file://` URL.

Rationale: the entry keeps the build cache in RAM, and warm `tier1` ran 48 s faster than cold (bench); a `tier1` cache reached 2.3 GB after one cold run and each `lym` build adds a prebuilt binary, so they need a bound inside tmpfs, which a farm kept busy would never reach if the trim waited for idleness on its own; modules travel from the caller, so Septim needs no module source for a run, and a module the caller lacks must not turn into a failed test.

### Added after Discussion (parent, 2026-11-29): Septim recordings for D9, D11 and the stand-ins

Decision: The operator ran, in WSL2 on Septim (user henri, 2026-11-29): grep -E 'drvfs|9p' /proc/mounts; cat /etc/wsl.conf; grep Seccomp /proc/self/status. Output, verbatim: /proc/mounts holds one 9p line and no drvfs line: 'drivers /usr/lib/wsl/drivers 9p ro,nosuid,nodev,noatime,aname=drivers;fmask=222;dmask=222,cache=5,access=client,msize=65536,trans=fd,rfd=8,wfd=8 0 0'. /etc/wsl.conf: '[boot] systemd=true / [user] default=henri / [automount] enabled=false / [interop] enabled=false appendWindowsPath=false' (one key per line in the file). /proc/self/status: 'Seccomp: 0' and 'Seccomp_filters: 0', so Septim's WSL2 kernel has seccomp. These are the recordings the stand-ins read; no Windows-drive drvfs line exists on Septim, since automount is off, so a drvfs recording is not needed while D19 keeps automount off.

Rationale: Replaces the Auto-mode assumption that the operator records these on Septim before the implementation run, and settles the unverified seccomp premise of D9 and D11.

### Added after Discussion (parent, 2026-11-29): Septim runs Ubuntu 26.04

Decision: Septim's WSL2 distribution is Ubuntu 26.04.1 LTS (resolute) from 2026-11-29, kernel 6.6.87.2-microsoft-standard-WSL2; the farm's setup and its apt answers target 26.04.

Rationale: The operator upgraded Septim from 24.04.5 after the earlier recordings; the kernel is unchanged, so the seccomp and mount recordings stand.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - pressure-walk-under-scheduler-lock (class design, severity MEDIUM, open in rounds 1)
  - receive-modules-refusals-untested (class design, severity MEDIUM, open in rounds 1)
  - trim-item-kinds-untested (class design, severity MEDIUM, open in rounds 1)
  - trim-target-unpinned (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D10: a `tier1` test shows the server sweeps a leftover run directory at start, that a start finding the RAM root already mounted keeps one mount and sweeps the leftover run directory in it, on a real tmpfs a killed server mounted in the helper's namespace, and that the server answers busy when free space is still under its floor after a trim.
- D13: a `tier0` test pins the trim's choice of files by last use, its target, and that it skips a binary in use; a `tier1` test shows a grant over the bound waits for active runs and trims before granting, that a module the farm lacks is sent and the build succeeds with `GOPROXY` on the file proxy, that a module missing from the caller's cache is downloaded and sent, and that a module the caller cannot get runs the tier locally.
