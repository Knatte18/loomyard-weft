```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens on the F1/F2/F3 change set (`codexengine.go`, `docs/overview.md`, `settings_test.go`).

No findings.

- **Codex limit:** `spec.ContextCap * autoCompactShareOfCap / 10`.
  - Cap 100000 gives 90000, which `buildLaunchCmd` writes as `model_auto_compact_token_limit=90000`.
  - Cap 0 gives 0, so the `> 0` guard in `command.go:126` omits the setting, as before.
  - Overflow is not reachable at any realistic cap.
  - Cap 1 truncates to 0, which means no limit, but no caller sets a cap that small.
  - `autoCompactTokens` has one writer, so no other caller changes behaviour.
- **Folded Claude test:** I traced each row against `claudeengine.go:223` and `settings.go:574`.
  - `NoAdvisor` leaves both keys absent.
  - `Advisor` writes `advisorModel` only.
  - `CapAtTheFloor` writes `autoCompactWindow` as 100000, which decodes as `float64` through `parseSettings`.
  - `CapBelowTheFloor` is refused before any write.
  - The parent's red-check broke the floor check and the key write, and the cap rows failed. The `Advisor` row passed in that run, as expected.
  - The `advisorModel` assertion survives the merge unchanged in logic. Its red-check was not run, and no `advisorModel` break exists in this change set.
- **Not a finding, per the rubric:** nothing in the changed tests pins the new 9/10 scaling on the Codex side. The `command_test.go` row builds `launchLine` directly, so reverting to `spec.ContextCap` would pass. The scaling is a single missing case, not a data-loss or corruption path.
- **Not a finding:** the `/ 10` in `codexengine.go` is a literal. The constant's doc says "in tenths", so the two stay readable together.

Further tool calls: none.
Throwaway repositories created: none.
