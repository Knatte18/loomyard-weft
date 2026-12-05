# Landlock trials in standalone binaries, run on Neve's ABI 11 kernel

Before more closed-area code goes into lym, this change tries how Landlock behaves for each assumption the area's design rests on.
It uses small standalone programs that run outside lym, so a wrong ruleset can lock out nothing but the program itself.
It adds the programs, their run script, the raw output of two runs on Neve, and a report:
`docs/research/platform/landlock-trials-2026-12.md`.
No lym code changes.

## What changes

- `docs/research/platform/landlock-trials/` holds seven `//go:build ignore` programs, one per question:
  `inheritance`, `socket-grants`, `tmux-domain`, `toolchain`, `account-links`, `threads-seccomp` and `failure-modes`.
  Each is self-contained on `golang.org/x/sys` and imports no lym package.
  Each prints one line per check with the result the design expects and `holds` or `DIFFERS`.
- `run.sh` builds them, `threads-seccomp` once with cgo off and once with it on, and runs each twice.
  Each run gets its own `mktemp` directory under `/tmp`; the script refuses to run inside tmux.
  It writes each run's output to `data/<binary>-run<n>.txt`.
- `data/` holds the 16 runs made on Neve (7.3.0-1007-oem, Landlock ABI 11) on 2026-12-05.
- The report lists per trial what was seen, and where the design holds or differs.
  `docs/research/README.md` lists it under platform, with status `open`.
- The cwd scan in `internal/lymcwd/enforcement_test.go` and the link-call scan in `internal/fslink/linkcalls_enforcement_test.go`
  allow the trials' directory, as they already allow the earlier probes.
  The trials take their scratch directory as their working directory and link only inside it.

## What the runs showed

Every assumption the trials reached holds, and both runs of each trial agree line for line, bar pids and paths.

- A domain binds the restricted process and all it starts, and leaves its parent and siblings unbound.
  The signal and abstract-socket scopes refuse across its edge with `EPERM`, and a nested domain cannot widen.
- `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` refuses every ungranted socket with `EACCES`, through a symlink and through `/proc/self/fd` too.
  The refused targets include the session bus, the systemd private socket, the system bus, the SSH agent and a datagram to the journal.
  A directory grant covers sockets made later, and a file grant is lost when the socket is made again.
- A tmux server started in a domain is reachable from a sibling domain only with a grant on its socket's directory.
  A command sent through `detach-client -E` runs under the attach client's restriction.
- `go version`, `go env`, `go build`, five `git` verbs and `claude --version` run under the area's allow list as they do unrestricted.
  The one denied path is Go's telemetry file under `~/.config/go`.
- A write grant on an account directory reaches neither link target,
  but an agent can replace the `settings.json` link with its own file and remove the `plugins` link.
- `no_new_privs` on one thread, then Landlock with TSYNC, then the seccomp filter with TSYNC reaches every thread, cgo or not.
  The reverse order works as well.
  `clone3` and x32 calls get `ENOSYS`, and children inherit both restrictions.
- A rule on a missing path fails at the `O_PATH` open before any Landlock call.
  The nesting limit is 16 domains.
  A descriptor opened before the restriction keeps its write and truncate rights.

## Design decisions

- The `DIFFERS` lines in `socket-grants` and `threads-seccomp` are faults of the trials, and the recorded runs keep the code they ran.
  - In `socket-grants`, the grandchild's nested ruleset granted rights it did not handle.
    The kernel refused that rule with `EINVAL`, so no nested domain was made.
  - In `threads-seccomp`, the ruleset gave no write on `/dev/null`, which `exec.Cmd.Run` opens when no output is set.
    That shows the area's `/dev/null` grant is needed by every Go program inside it.
  The report explains both in place.
- The programs restrict only the processes they start, and were run by the operator from a shell outside every tmux server.
  No hub process was restricted.

## To check by hand

- Three questions stay open, and the operator decides whether they hold up any area task:
  - whether a nested domain reaches a socket made in its outer domain;
  - whether Claude Code writes `.credentials.json` by rename, since no token refresh fell between the runs
    (`account-links -watch <duration>` across a refresh shows it);
  - what shell tools print in a working directory the ruleset leaves out.
- Two results go beyond what the design states:
  - an agent can replace its account directory's links;
  - a descriptor opened before the restriction carries its rights into the area.

## Merge danger

**Door:** two-way
**Blast radius:** docs
