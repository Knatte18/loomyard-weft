```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set for sibling or twin sites left stale (consistency lens).

**Findings**

1. **LOW** — the twin of F5 is left stale in `internal/strandbroker/doc.go:15`.
   - It reads "git runs one typed stage, commit or reset in the caller's own worktree".
   - F5 only changed the `docs/overview.md` line. The package doc says the same thing and still leaves out the records commit, which acts in the caller's records worktree.
   - Evidence: the set search for "stage, commit or reset" and its variants found this site. `internal/fabricengine/doc.go:87` is the same phrase, but `doc.go:94` of that file already covers the records committer, so I left it out.

**Sets I checked and found complete**
- **F1:** all four `commitOwnRecordsOnHost` call sites are `recordsgit.go:167`, `:187` and `:205` and `commitweftpaths.go:50`. Each takes the in-process commit only under `if !routed` and then returns `err`. Routed with an error therefore skips the in-process commit and returns the error at every site.
- **F3:** `run the git command again` appears only at `hostgitrequest.go`. `refuseEmbedded` has no caller besides the two in `decidegit.go`. No test asserts either old refusal text. `fabriccore/hostrun.go:92` is a separate merge-stage message, so it is out of scope.
- **F4:** `PATTERN-tent-git-writes.md:79` ("A stage refuses…") and `:164` stay consistent with the new rule.

**Calls made**
1. A grep with context over the four `commitOwnRecordsOnHost` call sites, to check that each returns the error when routed. My context showed only the callers' names, not their bodies.
2. A repo-wide grep for "stage, commit or reset" and "embedded repository or a gitlink" in `.md` and `.go` files, to find twin docs and the old refusal texts. My context did not show the other docs.

I created no throwaway repositories.
