```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's change set, which is 4 added lines in `docs/gate-farm.md` after line 95. No function or branch changed and no test was added.

**MEDIUM**: `docs/gate-farm.md`, "Where it shows that `wsl.exe` does not start with no one logged on, …"

The sentence tells the operator to look for something the log does not say, so they may not recognise the case that calls for the stored password.

Evidence, from reading `internal/gatecli/farmssh.go` without running it on Windows:
- `farmKeeperCommand` runs `{point}` before `wsl.exe {hold}`.
- The first WSL call in `farmPointPortCommand` is `$ip=([string](wsl -u root -e hostname -I)).Trim().Split(' ')[0]; if (-not $ip) { throw 'WSL has no address' }`.
- If `wsl.exe` cannot start WSL and prints nothing to stdout, the logged line is `WSL has no address`.
- If it prints an error to stdout, `$ip` is that text's first word, and the logged line is most likely the netsh failure, `netsh did not point port <port> at WSL <word>`.
- In both cases the throw skips the hold, so the `wsl.exe ended with exit code` line is never written. `wsl.exe`'s own message is not logged.

A sound change is to name what the log does show: an entry from each attempt after boot, such as `WSL has no address`, while the same commands work from a logged-on session.

The other new claim holds: "a later run of the setup script sets that back" matches step 7, which registers with `-LogonType S4U` and `-Force`.

Tool calls:
1. `sed -n 195,345p internal/gatecli/farmssh.go`: my context held only grep hits from this file, not the keeper and point-port commands.

No throwaway repositories created.
