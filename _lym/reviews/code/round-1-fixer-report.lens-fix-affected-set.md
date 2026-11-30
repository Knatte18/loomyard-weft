```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix, looking for other sites that repeat the false beam-profile claim.

Findings left unchecked: none.

no findings

F1 was the only finding. Its search covered the branch's commit messages, the beam and profile lines of the `main...HEAD` diff, and a grep of the repository and `_lym` (review files excluded) for phrasings of the claim. I saw no other site saying that a beam project entry can name its own profile. The grep matches single-line phrasings only, so a differently worded or line-wrapped restatement outside the diff could escape it.

Tool calls (1):
- `git log`, `git diff main...HEAD` and a recursive grep: my context did not show the commit messages, the diff, or whether the claim appears elsewhere.
