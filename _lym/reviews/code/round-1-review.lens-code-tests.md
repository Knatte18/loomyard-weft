```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds, find the test that would catch it breaking, and flag tests the diff adds that it should not.

**Critical behaviour → test that pins it**

- `openingSlug` reads the slug from `[operator] released &lt;slug&gt;:`, through the `released` entry in `slackKindPhrases`. Pinned by the new `Released` row in `TestOpeningSlug` (`internal/creelengine/slackpost_test.go:22`). It is a table row, not a new test, so it is fine. Without it, a released post's hub event would get an empty slug. That loses no data and corrupts no run state, so it is not critical anyway.
- The new `triageLine` wording (`internal/dobbyengine/triage.go:238`). The existing assertions in `internal/dobbyengine/intake_test.go:242` and `:264` match on `triageLinePrefix`, the listed items and the `new`/`due` suffixes, so the wording change keeps them green. The wording is fixed text, and the orch keys only on the unchanged `[dobby triage] ` prefix. It is not critical and needs no test.
- The host-pin sentence in both darn make-change fragments. This is static stencil prose, which the rubric exempts, so no test is required.
- The orch-role and board-policy rule changes. Static prose, exempt.

**Findings**

1. LOW · consistency · `internal/darnengine/spec_test.go:91`, used at `:130` and `:158`
   - **Summary:** the diff adds `measureOneHost`, a new assertion on the static prose of a stencil, which the rubric's Test economy bullet flags.
   - **Evidence:** the sentence sits unconditionally in Step 4 of both `contracts/stencils/darn/darn-fragment-make-change.md:31` and `darn-fragment-make-change-gated.md:58`. No input selects or drops it inside a fragment. The fragment choice itself is already pinned by `ungatedTestStep` and `gatedNoGateStep` in the same rows. So the new string checks only that the prose was typed.
   - **Fix:** drop `measureOneHost` and its two uses in the `wantInPrompt` lists, and put the constant-group doc comment back to its two-line form.

I found no narrow tests that a broad test could hold: the one test addition is a row in the existing table test.

Tool calls: none. Everything came from the inherited context. I created no throwaway repositories.
