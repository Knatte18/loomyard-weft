```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals for F1 and F2 as carried out in `internal/quarrycli/move.go`.

no findings

- **F1:** the proposed sentence matches `cli.go`. A destination is resolved from the worktree root and the link is taken at the anchor, so `sub/.scratch/x.go` is the right spelling for a worktree anchored at `sub`. It stays true where the anchor is the root, including standalone mode.
- **F2:** `dir.Name()` is the absolute path each root was opened with (`repoRoot` or `scratchLink`), so the joined path names the right file for both. The search of `internal`, `cmd` and `docs` showed no test or doc that quotes the old message.

I made no further tool calls and created no throwaway repository.
