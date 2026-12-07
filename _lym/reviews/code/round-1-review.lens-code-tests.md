```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **`fmt` armed from the records sibling acts on the code checkout.** `arm` picks `ResolveWithin` for `fmt`, and `WorktreeRoot` becomes the owner's checkout. If this broke, `fmt` would refuse code files or check paths against the wrong worktree.
   - Pinned by: `TestArm_WorktreeFileVerbsFromTheRecordsSibling` / "fmt rewrites a file of the checkout" (`internal/loomcli/armwithin_integration_test.go:56-69`).
   - On the old resolver this step fails, because the absolute code path is refused as outside the worktree. The claim holds.
2. **`lint-comments` armed from the records sibling lints the code checkout, not the sibling against a base it lacks.**
   - Pinned by: the same test, step "lint-comments lints the checkout" (`armwithin_integration_test.go:71-80`), which asserts `worktree == root`.
   - It fails on the old resolver.
3. **`arm` keeps the caller's cwd in `c.cwd` for `fmt`, so a relative path names the file from where the caller stands** (`internal/loomcli/arm.go:226-228`). If this broke, `c.cwd` would stay at `AnchorPath()`, set by `wireLightweight` (`wiring.go:389`). A relative path typed below the anchor would then resolve against the anchor, and `fmt` could rewrite a file of the same name that the caller never named. That writes to code outside the caller's intent.
   - Pinned by: **none**.
   - `TestFmtCmd` (`fmtverb_test.go:64-70`) hand-populates `cwd` on the receiver, so it never reaches `arm`.
   - The new test arms only from the sibling root with an absolute path.
4. **A cwd below the anchor is now accepted for `fmt` and `lint-comments`.** The `ResolveWithin` branch for a cwd inside the code worktree is the same branch as in item 1.
   - Pinned by: no `arm`-level test from a subdirectory.
   - Only resolver selection is involved, so I fold this into finding 1 rather than raising it separately.
5. **The `fmt` refusal names the worktree.** This is a message change, not critical.
   - Pinned by: `TestFmtCmd`'s refusal rows (`fmtverb_test.go:259`); the diff tightened that check.
   - No finding.

**Narrow-test check:** the new test is the only test in `internal/loomcli` that drives `c.arm` against a real hub fixture.
`TestFmtCmd` and `TestLintCommentsCmd_OverARepository` use hand-populated receivers and could not hold its `arm` path, so the new test is no redundant duplicate.
Its two steps share one fixture inside one test, which fits the "few broad tests" rule.

**Findings**

1. Severity MEDIUM, class `design`, location `internal/loomcli/armwithin_integration_test.go:83`.
   - Summary: no test pins `arm` keeping the caller's directory as `c.cwd` for `fmt` (`arm.go:226-228`), and no test arms either verb from a cwd below the anchor.
   - Why it matters: reverting the assignment leaves every test green. A relative path given below the anchor would then resolve against the anchor and could rewrite a file of the same name that the caller did not name.
   - Fix: add a step to `TestArm_WorktreeFileVerbsFromTheRecordsSibling` that arms `fmt` from a subdirectory of the code checkout and passes a relative path. A misformatted file of the same name should also sit at the anchor; assert that only the subdirectory's file is rewritten.
   - Evidence: `arm.go:226-228`, `wiring.go:389`, `fmtverb_test.go:64-70`, `armwithin_integration_test.go:44`.

**Tool calls**

1. A grep of the `loomcli` tests for `c.arm` callers, `PairRecordsSibling` and `ErrCwdOutsideAnchor`, plus the test function list. My context did not show which existing tests drive `arm` or pin the cwd gate.
2. The setup of `lintcomments_integration_test.go` and of `TestFmtCmd` in `fmtverb_test.go`. I needed it to judge whether either existing test could hold the new one or already covers `c.cwd`.

I created no throwaway repositories.
