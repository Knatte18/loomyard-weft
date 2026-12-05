```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F2, F3, F5, F6, F7, F8, F9; F4 was fixed differently, so it is out of scope).

No findings.

Cases I built and could not break:
- **F1:** `grep -qw uid=$(id -u {user})` does not confuse `uid=100` with `uid=1000`, because the `-w` word boundary rejects the longer match. A mount that already carries the farm user's uid is kept, so the script re-running at every logon does not remount it. A root-mode mount lacks the option and is dropped, then `mkdir -p` and `mount` run before `install -d` chowns anything.
- **F2:** the `'^{install}/'` anchor cannot match the script's own `sh -c "set -e; …"` command line or a `bash <install>/start-…` wrapper. Only an exec of a binary under the install directory matches.
- **F3:** the `provision_test.go` rows at lines 33 and 35 show the server refuses a `git` or `tmux` below the floor. The new `state.go` wording is true.
- **F6:** `ProbeMachine` is called only from `cmd/lymfarm/main.go`, and `serveOptions` builds its probes from `DefaultProbes()`. A nil `EffectiveUID` therefore cannot be reached outside the new test, which sets it.
- **F8:** `lymfarm --probe` never calls `LimitCoreDumps`, so changing the serve path leaves the probe mode as it was.
- **F9:** the trailer's claim holds. `mountTmpfs` in `internal/farmserve/ramroot_linux.go:26-29` logs and returns before any mount call when a tmpfs is already mounted.

Unverified:
- **F2:** whether a server restarted by `restartAs` carries an absolute path under the install directory as argv[0]. A grep for `argv` and `Exec(` in `update.go` matched nothing. A root server whose argv[0] is a bare name would escape the new pattern.
- **F7:** `grep -cx installed` counts one line per matching package entry. On a farm with a foreign architecture enabled, a multiarch library would count twice, the `-eq` test would fail, and apt would run on every logon. That is harmless unless the farm is offline, and no current evidence says a package is multiarch.

Tool calls:
1. One combined `grep` over `internal/farmserve/ramroot*.go`, `provision*.go`, `connection.go` and `update.go`. It checked the `mountTmpfs` behaviour behind the F9 trailer, whether the farm enforces a tmux floor (F3), and the argv path in `update.go` (F2). My context had none of those files.

I created no throwaway repositories.
