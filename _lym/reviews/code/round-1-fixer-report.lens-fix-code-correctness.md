```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

- **F1:** `tagsOf` yields full tag names, so `git tag -d` removes exactly the prime's two tags from the code origin. A beam that also archived the prime's pair pushes `root` again, and the parent's red run showed the test failing that way. The `r` pair goes through the same push path, which I read but did not run.
- **F8:** the only signature change is dropping `newRegisteredRunsFixture`. `newQueueHub` now calls `newRunsFixture`, the other callers' signature is unchanged, and the tier1 run compiled and passed on this tree.
- **Other changes:** they are comments, docs and a file rename, with no behaviour change.

Tool calls made: none.
