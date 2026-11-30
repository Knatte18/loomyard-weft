```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's change set.

no findings

What I ran:
- **Item 1, the named test's tier:**
  - A non-`tier3` test runs as before.
  - A `tier3` test goes to the parent. A reported result is read like the writer's own run, and leave means the writer makes the run.
  - Neither, no parent, or a refused post with no strand answering means diagnosing without the run. Each branch ends in a step the writer can carry out.
- **Item 3:** "the run item 1 names" resolves to item 1's run, including an allowed `tier3` run.
- **Test prefix:** `3. Run no `lym gate test` yourself` appears only in the gated fragment (line 31) and the two test constants. The ungated item 3 starts "3. Test with", so the gated rows' presence checks and the ungated rows' absence checks still tell the two lists apart.
- **Go changes:** the changes outside the tests are comments, so no caller or signature is affected. The fix added no new test.

Outside my lens: the review says `tier3` is not marked `manual` on this hub. The fixer's `sed` output of `_bolt/_lym/config/gate.yaml` shows `manual: true` on `tier3`. F1's premise still holds, because the comment at `internal/gatecli/green.go:337` says a call that names such a tier runs it.

Tool calls (1 of 6):
1. A grep for the no-gate prefix across `contracts/stencils` and `internal`, plus item 3 of the ungated fragment. My context lacked the ungated fragment's text.
