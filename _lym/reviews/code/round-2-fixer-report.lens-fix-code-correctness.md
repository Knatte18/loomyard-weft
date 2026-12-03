```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the `judgeMember` / `memberMayLand` / `memberPullRequest` split and its new test.

no findings

- **Read steps:** I traced each one for a nil seam, a failing call and a cause present. Each returns the same `(ok, err)` as the old inline code and calls no later seam after the first cause or error.
- **`memberPullRequest`:** a nil `Mode` yields a zero decision, so the run may land, as before. Every error path returns the error, and `resolveWithParentRule` receives the same arguments and deps.
- **Callers:** `judgeMember`'s signature and behaviour are unchanged for `landPrefix`.
- **New test:** the parent's red-check output shows every leave-out row failing when the rule always allows, and `NoCause` failing when it always refuses. The non-matching branches in `NoCause` also catch a dropped slug, repo or state match.

Further tool calls: none.
