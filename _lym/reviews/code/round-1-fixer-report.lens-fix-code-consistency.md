```yaml
lens: fix-code-consistency
outcome: reported
```

Directive: check the fix set for F2, F3 and F4 through the fix-code-consistency lens: sibling callers, tests, docs and twin sites.

Unchecked sets: none. I reran the set search for every finding:
- F2: every test that calls `Replayer.Claims`.
- F3: every test that pins ORCH.md wording.
- F4: every comment on the Bolt write lock and what renders under it.

Results:
- **F2:** `internal/heddleengine/replayer_test.go:79-82` is the only test that asserts the replayer's claims. It now covers `OrchPromptFileName` at the root and `sub/`+`OrchPromptFileName`. This matches `Claims` and its doc at `internal/heddleengine/replayer.go:25`.
- **F3:** no other test pins the "# Orch prompt" title or the "Shipped with lym" sentence. Those strings now appear only in `internal/heddleengine/orchprompt.go:89,100`. `TestRenderOrchPrompt`'s doc comment (lines 16-21) still describes what the test pins and makes no claim about the title or role-section wording.
- **F4:** every sibling comment that names what renders under the Bolt write lock already names ORCH.md:
  - `internal/heddlecli/cli.go:78-82`
  - `internal/heddlecli/doc.go:34-35`
  - `internal/heddlecli/verbs.go:350,488`
  - `internal/heddleengine/orchprompt.go:59`

  The rewritten `saveLocked` comment at `internal/heddlecli/verbs.go:666-667` agrees with all of them.

No findings.

I created no throwaway repositories. Tool calls:
1. A grep for `Claims(` in heddle tests and for the lock-comment and wording strings. My context did not hold the repo-wide search results.
2. A grep for Bolt write lock comments, for ORCH.md references in tests, and for the `Claims` doc. My context did not hold the sibling sites or the replayer's doc comment.
3. A read of `internal/heddlecli/cli.go:76-82,164-170` and `internal/heddlecli/doc.go:32-36,70-74`. My context did not hold the full text of those sibling lock comments.
