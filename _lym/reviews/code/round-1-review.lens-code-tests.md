```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: list each critical behaviour the diff adds or fixes and the test that pins it.

Critical behaviours and the tests that pin them:
- None. The review range `396fd1e3e..HEAD` is empty. HEAD is `396fd1e3e54e147579d43c4c696edc3bf3f887e1`, which is the merge base, and `git log` over the range lists 0 commits. The diff adds, changes or fixes no behaviour, so no test is owed.
- The diff adds no tests, so it has no narrow tests that one broad test could hold.
- Context only, outside the range: the flake fix the change description cites is `isEventRecordCommit` in `internal/configcli/configcli_integration_test.go:861-865`. It came in through `bbfccc5a6`, which is an ancestor of the base, and `TestConfigOverRealHub` already exercises it at lines 274 and 385. The decision record's entry "No bug fixed: overtaken by bbfccc5a6, no code or test change" rules out a new test.

Findings: none.

Tool calls: 0. The inherited context already held the empty range, the commit count and the `isEventRecordCommit` sites.
Throwaway repositories created: none.
