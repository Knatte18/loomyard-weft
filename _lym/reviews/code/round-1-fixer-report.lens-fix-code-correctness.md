```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the fixer's change set (F1–F4).

No findings.

- **F2 (`endStrayLine`):** The guard `facts.RequestRead && facts.Verb == verbCardVerify` leaves `RunnerLive` and `LineRecorded` false for a test-verb run or an unreadable request. `gatecore.EndsStrayLine` already returns false for both, so the outcome is unchanged. The only caller is the same function, so no signature changed.
- **F3 (`TestStatus`):** Each row's `render` closure calls the same `Status*` function the old tests called, and `cmp.Diff(any, any)` compares the same dynamic types. The fixer's red-check broke `StatusWaits` and the `AWaitWithNoHostIsARunOnThisMachine` row failed on `host`.
- **F4 (`TestDecideGoing`):** `PhaseText` has no other test caller in the context. The fixer's red-check broke `PhaseText` and both new rows, plus an existing one, failed on `Phase`. In the all-empty row the zero `Holders` matches the `GoingPlain` branch, and the row passed.
- **F1 (restored live steps):** The fixer broke the code each restored step covers, and each step failed (env module, untagged and prebuilt, plan edited, inert-only, `carry: false`).
  - The prebuilt step's `cmd/lym` cleanup only removes empty directories.
  - The env-module cleanup removes the hub and machine env files. Nothing under `internal/hubforge` mentions an env file, so the hub starts without one and the cleanup restores that state.

Throwaway repositories created: none.

Tool calls:
1. `grep -rln "env.yaml\|\"env\"" internal/hubforge/` and `ls internal/hubforge`. My context did not show whether the forged hub ships an env file that the env-module step's cleanup would delete.
