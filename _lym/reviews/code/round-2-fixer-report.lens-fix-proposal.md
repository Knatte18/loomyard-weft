```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposed F1 docs sentence that the fixer applied as written.

**MEDIUM**: `docs/gate-farm.md`, the added line "Where it shows that `wsl.exe` does not start with no one logged on,"

The log never says this, so the operator cannot check the condition that leads to the stored-password step.

- `farmKeeperCommand` runs `{point}` before `wsl.exe {hold}` (`internal/gatecli/farmssh.go:223`).
- `{point}` begins with `$ip=([string](wsl -u root -e hostname -I)).Trim().Split(' ')[0]; if (-not $ip) { throw 'WSL has no address' }` (`farmssh.go:208`).
- So if WSL does not start under the S4U task, the output is empty and the logged entry is a time plus `WSL has no address`. The hold is never reached.
- The entry names neither `wsl.exe` nor the logon state. An operator reading it has no stated reason to take the password step, which is the case the ruling wrote the sentence for.
- If the task itself never launches, the log gets no entry at all, and the added lines give no step for that.

A sound wording names what the log actually holds, for example: "Where its entries after the reboot read `WSL has no address`, WSL may not start with no one logged on;" followed by the existing stored-password clause. I infer the empty-output behaviour from the code; it has not been run on Windows.

Calls made (throwaway repositories: none):
- `grep` of `farmKeeperCommand` and `farmKeeperLog` in `farmssh.go`: my context held only the grep hits, not what the keeper logs.
- `grep` of `farmPointPortCommand` in `farmssh.go`: the earlier output did not include it.
