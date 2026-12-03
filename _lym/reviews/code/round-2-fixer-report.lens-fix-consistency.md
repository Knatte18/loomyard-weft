```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set (comment in `pawlwiring.go`, `claude-accounts.md`, summary bullet) for agreement with sibling text.

No findings.

- The new text agrees with the other places that describe the drop. These are `internal/pawlengine/doc.go:13`, `internal/pawlengine/deps.go:35`, `internal/landingshed/finalize.go:1051-1052` and `docs/reference/claude-accounts.md:91-92`. They all say the keys are dropped before the first mark and that a value set later is the beam's own. None claims that no one can set a value before the pair exists.
- The reference doc now says a key set before the first mark is dropped too, and the code comment and the summary bullet say the same. The code behaves that way, since `dropForkedAccounts` drops every key found in the worktree file while the pair is unmarked.
- The other bullets in the summary's Design decisions and Tests sections do not depend on the removed "no one can set a value" premise.
- The new text names no tooling in the repository files, so the names-of-the-tooling rule holds. The reference doc and the summary bullet say "the beam's setup" or "the setup before the first mark" instead of naming pawl rows.

Calls made:
1. `grep -rnE` across `*.md` and `*.go` for the drop's phrasing. My context held only the three edited files, not their siblings.
