```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F19 and F20 fix.

Sets I left unchecked: none. F19: I checked the rows of the card 14 deleted tests (`continue_pass_test.go`, `pausehold_test.go`, `step_test.go` from line 90, and the reopen test). F20: I checked the type declarations in the package's tests.

Findings:

1. **MEDIUM.** Changed scope: card 14's account of the deleted tests and card 13's rows (F19's set of rules lost row by row). Nothing prescribed holds "a continue pass runs under a pause covering the slug".
   - `TestBattenPreRun_ContinuePass` writes a live pause entry for the slug in every case, and its passing case asserts `err == nil` (`continue_pass_test.go`).
   - The rule is the `continuePass` branch of `battenPreRun` skipping `refuseByAct` (`arm.go:746-762`).
   - Card 14's case says only "a continue pass of a run its dobby drives passes and posts one detach notice", with no pause. No `continuePassReason` row can hold the skip, and `continue_pass_test.go` is the only battencli test that sets `continuePass = true`.
   - A fix is to add "under a pause entry covering the slug" to that card 14 case. The wiring case must make `runVerdict` answer from the pause record, or a skipped-pause break goes unseen.

2. **LOW.** Card 14's account of `TestBattenPreRun_ReopensTheWindowWithNoClientAttached`. Its `FreshStart` row (no status: no window command, no reconcile) has no counterpart.
   - The new `pastOpenWindow` rows cover only a status at Open-Window and one back at Run-Shed.
   - The seeded-run case in card 14 asserts neither effect.

On F20, the harness types I found are all reached by card 17's general "every harness, fake and recorder type" sentence, and their files are all in its `Custom` list. One wording note: the new parenthesis "the test files carry no build tag that would hide it from the `tier1` flows" holds only because `deploy_integration_test.go`'s `//go:build !windows` is a platform tag. That file declares no type.

Tool calls:
- `cat continue_pass_test.go`: my context had only its name.
- `cat pausehold_test.go` and `step_test.go` from line 90: I had not seen their rows.
- grep for build tags, local or grouped types, and `battenPreRun` in `arm.go`: I needed the tag fact and the continue-pass branch.
- grep for `PassExitOwnedElsewhere` and `continuePass` in tests: I needed to know whether another test holds them. The hand-over exit code is held by `createflow_integration_test.go` and `owner_test.go`, so it is no finding.
