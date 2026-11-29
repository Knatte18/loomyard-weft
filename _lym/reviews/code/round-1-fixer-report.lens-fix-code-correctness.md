```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round 1 fix commit.

I traced each changed function and branch and found one problem. I ran no tests, and I found no broken caller and no added test that would pass with its defect in place.

**LOW: free-text `{pr-title}` / `{pr-body}` bindings can rewrite unrelated parts of a recording**
- **Changed text:** `scenarios_test.go`, `editPullRequest`'s returned bindings, and the `MinSubstringBinding` check in `recordings_realgithub_test.go`.
- **Problem:** `placehold` replaces any bound value of six bytes or more wherever it occurs in response bodies, request bodies and reading JSON. An ordinary title can occur inside GitHub's own keys or values.
- **Example:** with the PR title `request`, the rules answer `"type":"pull_request"` is stored as `"pull_{pr-title}"`. `TestRecordings_Replay` binds that to `replay pull request title`, so `RequiresPullRequest` reads false against a recorded true. A title of `update` rewrites `updated_at` the same way.
- **Effect:** write mode accepts such a pull request and saves the corrupted recording. The failure only shows at the next replay, or not at all if the rewritten field is never read.
- **Possible remedy:** have write mode replay the new recording before saving it, or require a title and body that are distinctive enough not to collide.

Tool calls: none.
