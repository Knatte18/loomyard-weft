## Goal

The expected-finish chooser between the caller's slots and the farm's

Takes: farm-tier-run's farm lease, queue report, RunRecord.Host and no-verdict outcome. D15 whole: the pure chooser in internal/gateslot; the expected run time as the median WallSec of the last 20 verdict records on that host for the tier and gate key, with its fallbacks; the local queue simulated from free slots, holders' starts and the priority tickets; every waiter, PriorityOther included, holding a ticket that gains its tier and gate key; a rank-0 ticket outranking nobody; only tickets a live waiter holds counted, and an unheld ticket of any rank removed past the stale-ticket age; Holder gaining the gate key; the farm's figure from its queue report with trim and update holds; the estimate before acquiring and once a second while waiting; the farm on a tie; the 10 % move margin with the left request cancelled; a started run never moving; and the detached front's wait cap counting a call toward a host only when every verdict tier ran there, taking the longer host median.
Delivers: Each tier run queues where it is expected to finish first and moves when the other machine gets 10 % ahead.
Exports: the chooser function in internal/gateslot.

## Scope

The part changes these packages:

- internal/gateslot (about 700 changed lines)
- internal/gatecli (about 450 changed lines)

## Decisions

### D15 — The expected-finish chooser

Before acquiring, and once a second while waiting, the call estimates for each machine its expected finish: the expected wait plus the expected run time.
The expected run time on a host is the median `WallSec` of the last 20 records on that host of the same tier and gate key that ran to a verdict (not carried, abandoned or no-verdict).
With fewer than 3 such records it takes the same tier's records on that host of every gate key, then the other host's figure; with none at all it assumes the two equal.
The expected wait simulates that machine's queue.
Locally that is the free slots, the holders' starts with their tiers' medians, and the pool's priority tickets of equal or higher priority, counted as ahead.
The pool keeps its tickets in its hub-wide queue directory.
Every waiter, `PriorityOther` included, holds a ticket while it waits, and each ticket gains its tier and gate key;
a rank-0 ticket outranks nobody, since a waiter is outranked only by a ticket of a rank above its own.
The chooser counts only a ticket whose lock a live waiter holds, and removes an unheld ticket of any rank once it is older than the pool's stale-ticket age, so a crashed waiter counts as ahead of nobody.
`Holder` gains the gate key, so each local holder's expected run time is the median of its own tier and gate key.
On the farm it is the farm's queue report, which gives each holder's start and the expected run time its caller sent, and a hold for a trim (D13) or an update (D7), which counts as ahead until the last active run's expected end.
The call queues on the machine with the earlier finish, the farm on a tie, and moves to the other when the other's finish becomes earlier by at least 10 %; moving cancels the request it leaves.
A started run never moves.
The chooser is one pure function in `internal/gateslot`.
The detached front's wait cap weighs whole calls by call id; a call counts toward a host's figure only when every tier it ran to a verdict ran on that host, its no-verdict attempts left out, and the cap takes the longer of the two hosts' medians.

Bound: the farm is a candidate only while D6 holds and the farm is up (D9); a call with no farm candidate acquires locally exactly as today.

Rationale: the operator asked for the machine expected to finish first, from each machine's history for the tier plus its queue wait; keying by gate key keeps narrow card runs from making whole-tree runs look slow; the 10 % margin stops a waiter from flapping between queues; Wait records hold no priority and live per worktree, while the tickets already order the hub's waiters.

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

- The 10 % margin, the 20-record median and the 8 MiB per-run buffer are first values, unmeasured on a two-machine queue.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - latest-twenty-row-cannot-fail (class design, severity MEDIUM, open in rounds 1)
  - wait-loop-move-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D15: a `tier0` table test pins the chooser: a free slow machine against a busy fast one, the per-gate-key median and its fallbacks, the exclusion of no-verdict records, the local queue read from priority tickets, an Other-priority call behind Other-priority waiters, a crashed waiter's unheld ticket left uncounted, the tie to the farm, the 10 % move margin, no farm candidate, and the detached front's cap counting a call toward a host only when every tier it ran to a verdict ran there and taking the longer host median.
