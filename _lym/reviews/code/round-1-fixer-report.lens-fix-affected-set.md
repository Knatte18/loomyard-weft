```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix for F1–F4.

Unchecked findings: none.

no findings

- **F1:** the repo grep found the fallback described only in `chooser.go` and `doc.go`, and both state the new order. `ChooseMachine` has one production caller, `internal/gatecli/farmchoice.go:215`. The one gatecli test I read that seeds run records for a wait move (`farmrun_integration_linux_test.go`, around line 1000) expects the same figures under the new order. The record-free row I read in `farmchoice_test.go` is unaffected.
- **F2:** `_lym/landing/summary.md` no longer holds the retention sentence, "Every weighing in the run log" or the "about 100 s" wording. The commit message of `527ab1fc6` keeps the retention claim, which cannot be reworded.
- **F3:** both `localWait` loops, holders and waiters, receive the retained history. `farmWait` reads the reported `ExpectedSeconds` and has no history lookup.
- **F4:** the "keeps runs off" claim appears in the Go and docs trees only at `internal/gateslot/doc.go:81`, which is fixed.

Throwaway repositories created: none. No commits.

Tool calls:
1. Repo-wide grep for the fallback wording and history symbols: my context held only a narrower pattern.
2. Read of the `gatecli/doc.go` machine-choice passage and grep for age-bound claims: neither was in context.
3. Grep of the `_lym` records for the F2 claim wording: only `summary.md` was in context.
4. Grep of gatecli for `ChooseMachine` and record readers, including tests: the callers' sites were only partly in context.
5. Grep of gatecli tests that seed run records or expected finishes: not in context.
6. Read of the two matching test spans: not in context.
