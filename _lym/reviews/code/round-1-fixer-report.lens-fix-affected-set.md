```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1 (timed window before a heavy-tree wait):** Two other `started := time.Now()` sites precede a gate call in `detachfront_integration_test.go`. Neither can be wrongly failed by a unit wait.
  - The SIGTERM subtest at 771 starts its clock after `rig.call` and `waitInvocations`, so the unit is already held.
  - The long-cap subtest at 858 (now 860) only asserts a lower bound, `elapsed < 2*time.Second`, so extra wait time cannot fail it.
  - A grep of every `time.Since` and `time.Until` in the integration tests found no other upper-bound check.
- **F5 (in-process `RunGate` before a unit is taken):** The only in-process `RunGate` call in a subtest is `scopes_integration_test.go:1563`, which is the fixed site.
  - `test_integration_test.go:296` is the helper process entry point, not a subtest.
- **F6 (second farm under the parent's units):** `newFarmRig` is called in a loop subtest only in `farmattempt_integration_linux_test.go:374` (fixed) and `farmroute_integration_linux_test.go:132`.
  - The `farmroute` call sits in a parallel subtest whose parent holds no rig. It takes its own units through `newFarmRig`, so no hold is missing.
- **F7 (farm host assertion without the call's output):** Every `.Host != rig.machine` assertion in `farmrun_integration_linux_test.go` already prints the gate call's output. I checked the ones at 353, 387, 778, 806 and 1028, and 939 prints `out`.
  - The `farmroute_integration_linux_test.go:262` site is now fixed.
  - Two assertions are unchecked: `farmattempt_integration_linux_test.go:181` and `:269`. The review did not name them, and I did not read what they print.
- **F8 (`waitFarmStatus` timeout shows no status):** The fix is inside `waitFarmStatus` itself, so every caller gets the last-output message.

Calls made:
1. `grep` for `time.Now()` before gate calls, plus in-process `RunGate` and `holdHeavyTree` sites. I did this to check the F1 and F5 sets, which the context lacked.
2. `grep` for `.Host` and `newFarmRig(` uses. I did this to check the F7 and F6 sets.
3. `sed` of `detachfront_integration_test.go` 760-775 and 850-860, `farmrun` host assertions, and `farmroute` 125-135. I did this to see how `started` is used and what each assertion prints.
4. `sed` of `detachfront_integration_test.go` 836-875 and `grep` for `call(`. I did this to confirm the 858 subtest only asserts a lower bound.
5. `grep` for every `time.Since` and `time.Until` in the integration tests. I did this to check for other timed upper bounds.
