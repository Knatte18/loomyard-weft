```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every claim the fix added or rewrote in cards 1, 5 and 6 against the code at HEAD.

no findings

- **Card 5, the reread after a replay.** It holds. `commitEntry` rereads the base at `takeoverwrite.go:212`, and `statusFile` reads the wired names, the tree anchor at HEAD and the record's presence (`takeoverwrite.go:237-256`). `rewriteOverOrigin` returns `commitEntry`'s error alone at `takeoverwrite.go:287`, so a missing record lists no entry drop. The namespace is read once, in `land` (`takeoverwrite.go:180`).
- **Card 6, when the own-merge answer is false.** It holds. No local tip, no upstream or a tip equal to the upstream returns false at `handover.go:432-439`, and no commit beyond the upstream returns false at `handover.go:440-443`. The parent step runs only when the request names both a pair and a parent (`handover.go:90`, `101`).
- **Card 6, the count of three tag pushes.** It holds. `pushArchiveTag` calls `archiveTagPushHook` on every push (`archive.go:121-126`), and the parent tag goes through `pushArchiveTag` (`handover.go:493`). That makes the code tag, the records tag and the parent tag.
- **Card 6, the tag at the merge commit on the code origin.** It holds. The `internal/pairteardown` twin builds the same hub and asserts that tag in `f.h.CodeBare` (`internal/pairteardown/handover_integration_test.go:531-533`).
- **Card 6, pushing the prime's code branch with `--set-upstream` first.** This matches `mergeIntoPrime` at `internal/pairteardown/handover_integration_test.go:517`.

Calls made:
- `grep pushArchiveTag / archiveTagPushHook`: my context did not show whether `pushArchiveTag` calls the hook on every push, which the count of three rests on.
- `grep CodeBare internal/hubforge`: my context did not show which bare the prime's code worktree pushes to, which the claim about the tag on the code origin rests on.
