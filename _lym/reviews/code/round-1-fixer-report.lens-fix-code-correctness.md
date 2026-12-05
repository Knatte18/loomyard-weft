```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix-F1 change, which narrows the `want` list in `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit`.

No findings.

- The change replaces the three-string loop with one `strings.Contains(got.Findings, "Never commit")` check. The `"Commit each one"` absence check is unchanged. The `strings` import is still used, and no other caller or signature is touched.
- With the swap in place, `NewUndoCleanGate` findings hold "Never commit" and lack "Commit each one", so the test passes.
- The fixer's red-check had the swap disabled, with `Name == "clean-broken"`. The run showed the test failing at the assertions at lines 55 and 58, so the narrowed test still fails with the defect in place. The plain gate's findings hold "Commit each one" and lack "Never commit".
- The code was restored. `git diff --stat` afterwards showed only the test file changed.
- Dropping "a.txt" loses no separation, since it appears in the plain gate's findings too. Dropping "put each changed file back" is covered by `TestUndoCleanGate`.

No throwaway repositories were created. I made no further tool calls.
