```yaml
lens: code-correctness
outcome: reported
```

Task: check that the code this diff changes is correct (code-correctness lens).

**Per function or branch: the case I ran, and the result**

- **`farmSetupScript` step 9, how cmd.exe parses the line** (`internal/gatecli/farmssh.go:257`)
  - Case: the rendered line passes through cmd.exe as one double-quoted `-Command` argument.
  - It holds no `%`, `"`, `&amp;`, `^` or `!`. The `|`, `(`, `)` and `-or` sit inside the quotes and reach PowerShell as written.
  - Correct.
- **Step 9, operator precedence in the filter** (`farmssh.go:257`)
  - `-eq` and `-gt` bind tighter than `-or`, so the filter reads `(TaskName -eq 'lymfarm SSH') -or (@(matching actions).Count -gt 0)`.
  - Correct.
- **Step 9, task named `lymfarm SSH`, under any task path**
  - `$old` holds that task. `Unregister-ScheduledTask` gets its name and path.
  - It prints `Removed the scheduled task \lymfarm SSH`.
  - Correct.
- **Step 9, the old logon task's action**
  - The action was `Execute=cmd.exe`, `Arguments=/c "C:\…\lymfarm-setup.cmd" auto`.
  - The joined text matches the escaped `lymfarm-setup\.cmd`; `-match` ignores case.
  - Correct.
- **Step 9, task with no actions, or with a COM-handler action** (no `Execute` property)
  - `$task.Actions` is `$null`, or the property is missing (strict mode is off), so the joined text is `' '`.
  - That does not match, and the task stays.
  - Correct.
- **Step 9, a machine with no matching task**
  - `$old = @()`, the loop does nothing, `-not @()` is true, and it prints `No scheduled task of an earlier farm setup to remove`.
  - It exits 0.
  - Correct.
- **Step 9, one match**
  - `-not @($cimTask)` is false because the CIM object is truthy, so the "none" line is not printed.
  - Correct.
- **Step 9, `Unregister-ScheduledTask` or `Get-ScheduledTask` throws**
  - `$ErrorActionPreference='Stop'` ends the command, powershell exits 1, and `set failed=1` runs.
  - The script then prints `Setup failed` and the error message.
  - Correct.
- **Step 9, a task created by hand (`Neve SSH to WSL`) that runs some other script**
  - Neither match applies, so the task stays. This is what the decision asks.
  - Correct.
- **`renderFarmSetupScript`, the `{script}` placeholder** (`farmssh.go:268`)
  - The replacer maps it to `lymdirs.FarmSetupScriptName` (`lymfarm-setup.cmd`).
  - `{script}` appears only in step 9's comment and command, and the test checks that no placeholder is left.
  - Correct.
- **Script ending** (`farmssh.go:260-261`)
  - The `Ready` echo inside `( … )` holds no `)`, so the block does not close early.
  - `pause` now always runs, which is right now that no non-interactive caller exists.
  - An elevated relaunch through `Start-Process -Verb RunAs '%~f0'` passes no argument and is unaffected.
  - Correct.
- **`runFarmPair`'s format string** (`internal/gatecli/pair.go:282-285`)
  - It has 7 `%s` verbs and 7 arguments, in order: setupScript, packages, FarmUserName, port, farmSetupTitle, farmStart, farmSlots.
  - Correct.
- **`TestFarmPair`, refusal of a root destination** (`internal/gatecli/pair_integration_linux_test.go:476-486`)
  - `RunWithEnv` appends `PATH=&lt;isolated dir&gt;:…` after the inherited `PATH`, and os/exec keeps the last duplicate.
  - So the child's `ssh` reads an empty config, and it still asserts that the refusal text appears and that no token file is written.
  - Correct.
- **`TestRenderFarmSetupScript`, the leading-space `" Register-ScheduledTask"` check** (`farm_test.go:560`)
  - The check is for a word that should be absent. ` Unregister-ScheduledTask` does not contain it, and the old `; Register-ScheduledTask` did.
  - Correct.

**Findings**

None.

**Tool calls**

None; everything I needed was already in context.

**Throwaway repositories**

None created.
