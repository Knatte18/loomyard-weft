```yaml
lens: fix-proposal
outcome: reported
```

**Task:** fix-proposal lens, challenging the reviewer's proposals that the fixer carried out (F1, F3, F4).

1. **MEDIUM.** Changed text: `_lym/landing/summary.md`, "Candidates not taken", the "One git process for the commit" bullet: "the host still runs the confined `write-tree`, and then plain git for the tip's tree, `commit-tree`, the ref move and the commit line."
   - **What is wrong:** the tip's tree is not read by a git process. The claim came from F3's proposed text.
   - **Evidence:** `runHostCommit` calls `host.store.CommitTree(own.Tip)`. `internal/gitrepo/merge.go:321-332` reads that commit in process with go-git (`readGoGit` → `repo.CommitObject`).
   - **Change:** drop "the tip's tree" from the list of plain git runs.

F1 and F4: no findings. The `git: ` prefix that F4's summary text calls "former" is what `internal/gitshim/run.go:90` prints.

No throwaway repositories created.

Tool calls (1 of 6):
- One Bash call: a grep for the shim's `git: ` prefix, a grep of `CommitTree` and `CommitSubjects` in `internal/gitrepo`, and `git log -S'201 ms'` on `doc.go`. My context held none of the three.
