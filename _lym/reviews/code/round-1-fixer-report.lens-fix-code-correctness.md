```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's changed code through the correctness lens (run inputs, callers, whether each added test fails with the defect in place).

**Findings**

1. **LOW** — `internal/landingshed/fixerrun.go#startFailure`, read with `runFixer` (lines 210-221 of the same file).
   - A setup-screen start no longer rolls back the fixer-attempt record.
   - Before the fix, `startFailure` returned the cause, so `WriteFixerAttempts(attemptsPath, original)` ran and the transient result carried `original`.
   - Now `startFailure` returns nil for `ErrSetupScreen`, so the generic `if runErr != nil` branch returns `session.rec`, the record with the attempt already counted.
   - A setup-screen failure therefore burns a fixer attempt that a never-started session does not. The operator logs in and reruns, and the run has one fewer attempt than the start failure justifies.
   - The same applies to the `startFailure` callers in `fixreview.go` and `aheadalign.go`, which the context shows only as `startFailure` followed by `runErr != nil`.
   - The correct behaviour is unclear: attempts may legitimately stay consumed, and no test pins either way.

**Checked, no finding**

- `setupScreenError.Is`:
  - `errors.Is(setupScreenError{...}, ErrSetupScreen)` calls the `Is` method and gives true.
  - `errors.Is(ErrNotStarted)` still holds through `Unwrap`.
  - The struct is comparable, so there is no panic.
- `shedtransient.Class`:
  - `errors.Join(ErrNotStarted, ErrSetupScreen)` gives `""` from the new first case.
  - A mark already on the error still wins before the switch.
  - `Mark` returns the error unchanged.
- The `burlerengine` `fix.go` and `review.go` guards:
  - A setup-screen error falls to the default `burler: shuttle run: %w` branch and keeps the sentinel.
  - Neither `NotStarted` flag is set, so the `ErrNotStarted` rewraps in `shedadapters` no longer apply.
  - Which `ErrNotStarted` rewraps `shedadapters` makes outside those two paths is not covered by the context.
- `setupScreenShown`:
  - The theme fixture has its caret below its heading, and the login-picker row has `❯` after `Select login method:`. Both stay `StartupSetup`.
  - Prose quoting a heading above an input box is cut off by the box rule.
  - A heading in prose with no box and no caret returns false and classifies as Pending.
- `markOnboardingDone`:
  - `errors.Is(nil, ErrDecode)` is false, so the success path is unaffected.
  - A missing directory still reads as not found: `ReadJSON` reads without the lock when the lock directory is absent (`state.go:102-120`), so the new `MkdirAll` after the read is safe.
  - The `way forward: repair or remove <path>` text matches the test's assertion.
- Added tests:
  - The `shedtransient` row, the `startup_test.go` `wantSetupScreen` assertion, the `Startup` Pending row and the malformed-file row each failed when the code they cover was broken (the fixer's red-checks, matching the failure output in context).
  - Not added or not red-checked: the `burlerengine` and `landingshed` guards, the `MkdirAll` 0o700 mode, and the `accountverbs.go` `loginStep` change. These are not rated findings under the rubric, since they only land a wrong sentinel route or message and corrupt no state.
- `TestSetupWayForward` still compiles after the `inArea` field was removed.

**Throwaway repositories created:** none.

**Further tool calls**
1. `sed -n 100,150p internal/state/state.go` plus a grep for lock and mkdir sites: read to confirm that `ReadJSON` on an absent directory reads without the lock, so a fresh area config directory still seeds. My context lacked the file.
