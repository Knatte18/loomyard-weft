```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 change set against its callers, docs and tests.

**Unchecked sets:** none. F1 is the only finding the fixer changed. I reran the searches for its stage-add call sites (both routes go through `addInOwnStart`, and I saw no other confined add) and for its start-count claims.

**Findings**

1. **MEDIUM**, `_lym/landing/summary.md`, "Now a host step starts tenter once, and a stage step twice": a records commit starts tenter three times.
   - `runHostRecordsCommit` (`internal/fabricengine/hostrecords.go`) calls `host.Stage`, whose add has its own start through `stageThroughCopy` and `addInOwnStart`.
   - It then calls `host.treeOverTip`, whose add has another start through `addInOwnStart`.
   - Both sit beside the shared `h.runner`.
   - The parent ruling quoted in F1 says "a stage step may start tenter twice, every other step once". The review's `fix` asked for both adds, so the code follows it, but the stated count is false for this step.
   - `internal/fabricengine/doc.go` names both adds but gives no count. The `HostGit` doc and `OpenHostGitFor`'s doc say only "a stage's add", which does not tell a reader that a records commit makes two extra starts.

2. **LOW**, `internal/gitexec/doc.go`, "Each request and answer line carries a secret of that shell's start, so a git's child cannot forge one": the claim has no conditions.
   - It holds only with Yama's `ptrace_scope` of 1 or more, and with the kill of leftover processes in a PID namespace.
   - Without that namespace, a surviving process can open the shell's request pipe through `/proc` for reading and take the secret from the next request line.
   - The `Runner` doc in `runner.go` states the Yama condition. Its PID-namespace sentence does not say the secret depends on it, although F1's `fix` asked for that.

I created no throwaway repository.

**Tool calls**
- grep for stage and index-write call sites: the context did not list every caller.
- grep for start-count wording across `internal` and the summary: the fixer's earlier search failed partway and was truncated.
- `sed` and grep of `gitexec/doc.go`, `gitrepo/doc.go`, `gitwrap.go` and the broad test: the current text of these sibling docs was not all in context.
- `gitshim/doc.go` and its log: it makes a start-count claim the context did not show. It concerns a brokered commit, so it still holds.
- the summary's design and test sections, plus a grep of other tests for the answer-line format: the edited middle of the summary was not shown whole, and no other test depends on the format.
