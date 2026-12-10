```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each proposal the fixer carried out as proposed (F2, F3, F4), as the fix-proposal lens.

no findings

- **F2:** adding `!r.Claims(OrchPromptFileName)` and `r.Claims("sub/"+OrchPromptFileName)` matches `Claims` at `internal/heddleengine/replayer.go:28`, which compares exact root paths. I could not build a case where the proposal is wrong. The red-check showed `NameAndClaims` fails once the claim is dropped. Leaving the subtest parallel, with no reader installed, keeps the package's parallel tests valid.
- **F3:** the shortened item only matches the role's widened fence block, which no entry or glossary text contains. The order check still holds: the red-check run, with the role moved ahead of the entries, failed at `orchprompt_test.go:64`. The test's doc comment still says what the test pins ("the role whole in a fence widened past its backtick run, after the entries"), so dropping the title check leaves no stale claim.
- **F4:** the new comment matches `saveLocked`, which calls `RenderOverview` and then `RenderOrchPrompt` under the Bolt lock. The two-sentence form passes `lint-comments`.

Further tool calls: none. Throwaway repositories created: none.
