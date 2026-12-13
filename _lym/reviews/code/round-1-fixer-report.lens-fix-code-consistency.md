```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F5 change set.

Sets left unchecked:
- F2: I searched for every symbol the finding names and for other restricted-open seams. I did not diff every base-era caller of the deleted area packages for further survivors that are still reachable through a nil or default seam.

Findings:

1. **MEDIUM: commit `3e21b103f` (the F1 commit) also holds F2's four `hostinstall*.go` deletions, so that commit does not build.**
   - Changed text: `internal/shuttleengine/hostinstall.go`, `claudeengine/hostinstall.go`, `codexengine/hostinstall.go` and `shuttleengines/hostinstalls.go`, all deleted in `3e21b103f`.
   - Cause: `git rm` had staged them before the `git add internal/dobbyengine internal/configcli && git commit`.
   - Evidence: `git show --stat` lists the four deletions under `3e21b103f`. `pluginsDirName` was declared only in the deleted `claudeengine/hostinstall.go`, is still used by `claudeengine`, and is redeclared in `usersetup.go` only in the next commit, `f4d30cff7`.
   - The final tree is fine. The F1 subject also does not describe the deletions, and F2's commit is missing them. Amend and history rewriting are not available here, so the fixer-report should say it.

The other sets agree:
- No references to the deleted symbols remain in Go, Markdown or YAML outside dated research.
- Both loops that read `autonomy_cells` skip the removed row.
- The F3 and F4 claims have no stale twin in live docs. The one `OtherArea` mention is in a dated research doc the fix did not touch.

Tool calls (3):
- grep for the deleted symbols: I had not seen a post-edit search.
- grep for the F3, F4 and F1 sibling claims and loops: not in context.
- grep for restricted-open seams plus `git show --stat` on the new commits: the commit contents were not shown.
