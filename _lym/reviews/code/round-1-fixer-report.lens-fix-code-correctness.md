```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

no findings

What I checked:
- **`gitrepo.HeadContains` and `CommitContains`:** the results for invalid, absent and unborn inputs match the old behaviour. The existing callers and the rows in `blobread_integration_test.go` and `parity_test.go` still hold. The new method reaches go-git only through `readGoGit`.
- **`fabricengine.HeadContains`:** walking from the HEAD it read removes the H→X→H window. Errors are not cached.
- **New tests:** by reading, each fails with its defect in place:
  - the records tip or origin code tip dropped from the comparison;
  - the sha or HEAD dropped from the `HeadContains` key;
  - a limited walk that reads past the kept commit;
  - the empty-`originTip` branch removed.
- **Comments:** the changed ones agree with the code on the inputs I traced.

Tool calls:
1. One `bash` call reading `cmd/lym/gitrepoboundary_test.go`, the `HeadContains` rows in `blobread_integration_test.go`, and greps of the other `gitrepo` tests and docs. My context lacked these callers and the guard tests, and the gate run covered neither `cmd/lym` nor any other tier.
