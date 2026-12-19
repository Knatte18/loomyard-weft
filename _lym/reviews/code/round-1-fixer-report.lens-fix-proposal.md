```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed (F1, F2, F3, F6, F7).

**1. BLOCKING: `internal/lymcwd/lymcwd.go`, `ErrRecordsSiblingMissing` and its refusal text (F3's proposal, F2's sentinel)**

A missing records sibling does not show that creation died, but the message tells the reader to run `lym fabric remove --force <name>`.

- **Case:** a finished pair on a subdirectory-anchored hub loses its records worktree, for example because the directory was deleted by hand, and its code worktree holds uncommitted work.
- **Result:** every resolver now says to run the command again, or remove the worktree with `--force` if its creation died. `--force` discards the uncommitted work.
- **The right step:** `lym fabric reconcile` recreates the records worktree. `internal/fabricengine/origin.go:151` says "run `lym fabric reconcile`, which recreates the records worktree", and `internal/fabriccore/reconcile.go:375` (`recreateRecordsWorktree`) does it. `beamDescribeFacts` in `internal/beamcli/dobbyagents.go` names the same way forward.
- **Also wrong:** the sentinel's doc ("The creation of such a pair has not finished: it is still running, or it died") is false for this case. The "not fully created" wording in `ResolveForCleanup`, `CodeWorktrees` and `docs/shared-libs/lymcwd.md` inherits the assumption.
- **Change:** have the message name `lym fabric reconcile` first, and offer removal only for a create that died and left nothing to keep. I did not run reconcile against a half-made pair.

**2. LOW: `ResolveForCleanup`'s doc, "No new files belong under such a Location" (F2's proposal)**

Removal does write under that location. The parent's own run showed `?? .lym/` appearing in the half-made worktree during `lym fabric remove`, which then refused it as having uncommitted changes. F2's premise that such a pair can be cleaned up therefore holds only with `--force`. The root anchor was also what these paths got before the branch, so this is not a regression. The fixer report should say that plain `remove` still refuses such a pair.

F1, F6 and F7: no findings.

Tool calls:
1. Read `reconcile.go` lines 180-260 and grepped for how a missing records worktree is restored, because my context did not show reconcile's handling of one.

No throwaway repository created.
