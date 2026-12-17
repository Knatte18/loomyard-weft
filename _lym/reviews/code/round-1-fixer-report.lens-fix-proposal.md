```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals (F1, F2, F4, F5) that the fixer applied as written.

**MEDIUM — F4: a failed `wsl.exe` hold is still never logged**
- **Changed text:** `farmKeeperCommand` (`internal/gatecli/farmssh.go`), its comment "An error is appended to the log with its time", and the matching lines in `docs/gate-farm.md` ("The task appends its errors") and `_lym/landing/summary.md` ("the task appends the error").
- **Problem:** `wsl.exe {hold}` is a native command. A non-zero exit throws nothing in PowerShell, even under `$ErrorActionPreference='Stop'`, so `catch` never runs.
- **Concrete case:** `{point}` succeeds, then `wsl.exe -u root -e sleep infinity` exits at once with an error. The loop sleeps 60 s and repeats forever, the task stays Running, and `keeper.log` gets no line. That is the silent failure F4 describes. The proposal only replaced the body of `catch`, so it inherited this gap.
- **Where the failure comes from `{point}` instead:** the log gets `WSL has no address` rather than `wsl.exe`'s own message.
  - I believe, but have not verified, that `wsl.exe` prints its own errors to stdout. If so, `$ip` would be the first word of the error, so the empty-address throw would not fire either.
- **Possible change:** after the hold, add `if ($LASTEXITCODE -ne 0) { throw ('wsl.exe ended with exit code ' + $LASTEXITCODE) }`, with its assertion in the decoded-keeper list of `TestRenderFarmSetupScript`.

**F1, F2, F5:** no findings. F5 still rests on an unverified point: that `Stop-ScheduledTask` still reaches the old instance after `Register-ScheduledTask -Force`. If it did not, the old keeper `powershell.exe` would survive, because the process filter does not match it. I could not build that case from the code, so name it as unverified in the fixer-report.

Tool calls: none. No throwaway repositories created.
