```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness review of the diff. I walked through every function and branch the diff adds or changes, with one concrete case each.

**List: function or branch, the case run, result**

- `encodePowerShellCommand`: tried an empty command, a command made only of ASCII, and a rune above the BMP, which `utf16.Encode` turns into a surrogate pair. Each gives the base64 of the little-endian bytes. Correct.
- `renderFarmSetupScript`: port `2222`. `fill` leaves `{point}` and `{keeper}` alone because it has no rule for them, and the second replacer fills both. The filled point command holds no `{keeper}` and no line feed. The keeper is encoded before the CRLF conversion and holds no `\n`. Correct.
- Step 6 batch line `-Command "{point}"`: the filled command holds no `%`, `"`, `^` or `!`, and its `|` sits inside the double quotes, so cmd passes it through. When WSL has no address, the uncaught `throw` under `-Command` exits 1, so `failed=1`. When netsh fails, it throws and exits 1. Correct.
- Step 7 batch line: base64 holds no `'`, `"` or `%`. The line is about 4.2k characters, under cmd's 8191 limit. Correct.
- Step 7 on a first run with no task: `Get-ScheduledTask … -ErrorAction SilentlyContinue` pipes nothing, so `Stop-ScheduledTask` does not run. Correct.
- Step 7 on a rerun over an earlier setup's keeper window: the `cmd.exe` whose command line matches `lymfarm SSH` and its `wsl.exe … sleep infinity` are both stopped. The running setup script is never matched: its `cmd.exe` command line is the script path, and the step's own process is `powershell.exe`. The `lymfarm watch` window's `wsl.exe -u lymfarm` is not matched. Correct.
- Step 7 on a rerun with the task running: the task is stopped and its `wsl.exe` child is stopped by the filter. Then the task is registered with `-Force` and started; under default `IgnoreNew` it starts one instance. Correct.
- Step 7 when `Register-ScheduledTask` throws after the stops (for example, the account cannot use S4U): the step exits 1 and the setup prints `Setup failed`. But every keeper is already stopped and none is started, so a machine that served through its old window is left with nothing holding WSL. **Finding 2.**
- Step 5 on a rerun: the new task's action is `powershell.exe -EncodedCommand …`, which does not hold `lymfarm-setup.cmd`, so step 5 never removes the task step 7 keeps. Correct.
- `farmKeeperCommand` at boot before WSL is up: `wsl -u root -e hostname -I` starts the VM itself.
  - Empty address: it throws, the catch runs, it waits 60 s and retries. Correct.
  - wsl fails: wsl.exe writes its error text as UTF-16 to stdout, so `$ip` is a non-empty garbage token. `netsh add` then fails, `$LASTEXITCODE` is non-zero, and it throws and retries. Correct.
- `farmKeeperCommand` when `sleep infinity` returns or fails at once (`wsl --shutdown`, or the distribution cannot start): a native exit does not throw, so it waits 60 s and points again at the new address. This matches docs/gate-farm.md. Correct.
- `farmKeeperCommand` catch branch: `Write-Host $_` in a scheduled task with no console sends the error nowhere. While the task stays in Running, it shows no last result either. **Finding 1.**
- `runFarmPair` first branch: five `%s` verbs and five arguments. Correct.
- `runFarmPair` default branch: two `%s` and two arguments, so the format is correct. For a farm machine whose last setup was the earlier script (keeper window, no task), the line says the task keeps the farm reachable from every boot, which is false. It also drops the only remaining hint that the script needs one more run. **Finding 3.**
- `TestRenderFarmSetupScript` decode: a missing `-EncodedCommand ` gives `found=false` and reaches `Fatalf`; base64 of odd length or invalid base64 also reaches `Fatalf`. Correct.

**Findings**

1. **MEDIUM**, design. `internal/gatecli/farmssh.go`, `farmKeeperCommand`: when the keeper fails, the error is swallowed. `catch { Write-Host $_ }` writes to a host that no one reads in a non-interactive scheduled task, and the task stays Running. A keeper that never gets WSL up, such as when `wsl.exe` refuses to run under the S4U principal, leaves no trace for the operator.
   - Evidence: the `farmKeeperCommand` const in diff 002, line 154.
   - The `_lym/landing/summary.md` "To check by hand" section says "the task logs the error and retries every minute"; no log exists.
2. **LOW**, design. `internal/gatecli/farmssh.go`, step 7 line: the old keepers are stopped before the new task is known to register. When `Register-ScheduledTask` throws, the step exits with no keeper running. A farm that was up through its earlier window stays unheld until the operator fixes the cause and reruns. Registering with `-Force` before the stops would leave the old keeper running on that failure.
   - Evidence: the step 7 `powershell` line in diff 002, line 225.
3. **MEDIUM**, design. `internal/gatecli/pair.go`, default branch of `runFarmPair`: on a farm machine whose last setup was the earlier script, the message says "its task lymfarm SSH keeps the farm reachable from every boot", but no such task exists there. The message no longer names the setup script, so the operator is never told it needs one more run.
   - Evidence: diff 002, lines 295–297; pair.go lines 306–308.

Tool calls: none; all evidence came from context I already had. I created no throwaway repositories.
