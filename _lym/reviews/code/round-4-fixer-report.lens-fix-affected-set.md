```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1 set:** the only hand-written `claudeAiOauth` file is `loginWithToken` at `selfreading_test.go:111`, and the fix covers it. The one other test-side reader of that shape is the new check in the contract test. The match in `docs/research/platform/account-dir-trials/session/main.go` is research code, not a stand-in for the credentials file.
- **F2 set:** no `both-windows` reference is left in the repository, outside the review and run-record directories I excluded.

Tool calls:
1. grep for `claudeAiOauth` across `.go`, `.md` and `.yaml` files: to find every writer and reader of the credentials shape, which my context did not hold.
2. grep for `both-windows` across the repository: to find leftover references beyond the one summary bullet.
