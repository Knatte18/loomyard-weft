```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens over the farm setup diff. I listed each critical behaviour and the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **The setup script registers no task that starts the farm at boot or logon.** This is the fixed bug. `TestRenderFarmSetupScript`'s `startsAtLogon` loop pins it (`internal/gatecli/farm_test.go:560-564`).
   - The leading space in `" Register-ScheduledTask"` keeps the check off the new `Unregister-ScheduledTask`.
   - The old step 9 had `; Register-ScheduledTask` and `-AtLogOn`, so this loop fails on the base code (`farmssh.go` old line 102 in the diff).
   - Pinned.
2. **Each run unregisters the earlier tasks: `lymfarm SSH` and any task whose action runs `lymfarm-setup.cmd`.** `TestRenderFarmSetupScript` pins it with three `want` entries at `farm_test.go:552-554`:
   - the escaped file-name match `$name=[regex]::Escape('lymfarm-setup.cmd')`;
   - the title match `$task.TaskName -eq 'lymfarm SSH'`;
   - the `Unregister-ScheduledTask … -TaskPath … -Confirm:$false` call.
   
   The action clause `-match $name` and the "Removed the scheduled task" message have no assertion. These are single branches inside one PowerShell line that no Linux test can run, so they are no finding. Pinned.
3. **The `{script}` placeholder renders.** `TestRenderFarmSetupScript`'s placeholder loop pins it at `farm_test.go:539`, and the `Escape('lymfarm-setup.cmd')` assertion pins the rendered value. Pinned.
4. **Pair refuses a root destination before it writes anything.** The diff changes this existing check: it now runs under `isolatedSSH`'s environment through `lymbin.RunWithEnv` (`pair_integration_linux_test.go:476-486`). It still asserts:
   - a non-zero exit;
   - the refusal text naming root;
   - no token file afterwards.
   
   Running under an empty ssh config only removes the operator's config from the test's input. The test still checks what its comment says ("whatever the operator's ssh config says"). Nothing is loosened. Pinned.
5. **The closing `pause` always runs (the `auto` argument is gone).** Nothing pins it. It is not critical: a wrong result lands no wrong code and corrupts no data or run state. No finding.

**Narrow tests the diff adds:** none. Every new assertion is a row or loop in the existing broad `TestRenderFarmSetupScript`, and the diff adds no new top-level test.

**Findings:** none.

**Tool calls:** none. My context already held both tests, the script and the diff.

**Throwaway repositories created:** none.
