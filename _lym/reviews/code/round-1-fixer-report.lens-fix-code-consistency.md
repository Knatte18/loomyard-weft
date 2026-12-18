```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix's change set (F1–F4) for agreement with its surroundings.

Findings whose set I left unchecked: none.

No findings.

- The `switchAccountAtLimit` callers are the held path in `wait.go` and `takeAPIErrorLimit`, and the new doc covers both.
- The comments I read on `AccountSwitcher`, on `APIErrorResend`, and in the relaunch section of `doc.go` still agree with the changed comments.
- The new `apiErrorRetryBackoff` lines match the `boundAPIErrorStall` doc and code. The `stallResentAt` addition matches the clears in `takeAPIErrorLimit`.
- The F1 `Root-Cause:` trailer is in the commit's last paragraph.

Calls made:
- `grep` for the account-switch callers and descriptions: my context did not list every site.
- `grep` for uses of the back-off constant and the re-send state: my context did not show uses outside `apierrorretry.go`.
- `sed` read of parts of `rundir.go`, `hold.go` and `doc.go`: my context did not hold these sibling docs.
