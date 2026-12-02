```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

- **Production code:** the fix changed none. `check.go` is restored, and `git diff --stat` was empty after the red-check.
- **Merged `TestCheck` row (`SettledRiskCarriedByAPartAndListingATaskItDoesNotName`):** I ran `settledRisks` by hand on its input.
  - `settleRiskOnDoneTask` leaves the bullet in `settled.Risk`, with `Landed = [done-task, other-open]`, and `Parts[1].OpenRisks` carries the same bullet.
  - The bullet check passes.
  - The carried-by-a-part branch (`check.go:248`) adds the first `risk-settled-invalid`.
  - `Landed` is non-empty, so that branch adds nothing.
  - `other-open` is not set in backticks in the bullet, so the landed-not-named branch (`check.go:259`) adds the second finding.
  - `done-task` is done on the board, so `openWork` is false and there is no third finding.
  - That gives `[risk-settled-invalid risk-settled-invalid]`, which matches the row's expectation and the green gate.
- **Red-check:** the transcript shows the row failing with one finding where two were wanted, once with each branch disabled separately (`if false &&` at line 248, then at line 259). Each break is caught, so the row fails when either branch is broken.
- **Dropped rows (no landed task, no record bullet):** the remaining rows still exercise `settledRisks`, and the rubric says such a drop is a finding only if it leaves a critical case uncaught. The open-task refusal row stays, and it is the one that guards a missing dependency.
- **`config_test.go`:** the removed `wantSentences` string leaves the `code-tests` entry at its one pin. No other code reads that map entry, and the lenses package passed in the gate.

No throwaway repositories created, and no further tool calls made; the context already held everything this lens needed.
