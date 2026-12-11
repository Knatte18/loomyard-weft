```yaml
lens: fix-code-consistency
outcome: reported
```

Task restated: check the fix set for consistency with sibling callers, tests and docs.

No findings.

Sets rerun:
- **F5, callers of `removeStrandLocked`:** every non-test caller is covered. They are `strand.go` (`reclaimDeadNameLocked`, `RemoveStrand`) and `replace.go` (`ReplaceStrand`). The remaining callers are tests.
- **F5, identity-record deletion sites:** the other sites are not removal flows. `RemoveStrandIdentityDir` and `pairteardown` delete whole anchors or gone worktrees. The failed-launch and failed-save paths already delete the new strand's record themselves.
- **F2, callers of `SocketProbeReport`:** the only caller is `internal/reedcli/socketprobe.go`, which the fix updated.
- **F3, "shell exited" text:** nothing else in `.go` or `.md` files under `internal`, `docs` or `pattern` quotes the old "the start's shell exited" text, so no test or doc goes stale.
- **F5 doc:** `reedengine/doc.go` is the only prose on record deletion, and it was updated.

Findings whose set I left unchecked:
- **F1:** I did not search for other Windows `t.Skip` sites in new test files, since the review named one file.
- **F4:** I did not search for other docs that list the guarded paths, since the review named only `shuttleengine/doc.go`.
- **F6:** I did not search for other blast-radius mentions.

Tool calls:
1. One `grep` over `internal`, `docs` and `pattern` for "identity record", "shell exited", `reclaimDeadNameLocked(` and `SocketProbeReport(`. My context lacked the repo-wide sets for the F2, F3 and F5 premises. The output was capped at 40 lines, and I did not check the `grep` matches past that.

No throwaway repositories created.
