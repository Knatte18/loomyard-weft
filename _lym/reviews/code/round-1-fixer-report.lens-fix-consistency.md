```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for stale or disagreeing siblings (fix-consistency).

- **LOW**, `internal/boardengine/doc.go:169-171` (F7): the new Account-column lines were put in the middle of the Settings paragraph, so the following "A line under it names the gate slots…" no longer refers to the Settings table.
  - Evidence: lines 166-168 describe the Settings table and its row. Lines 169-170 now speak of entry tables and an open plain project's facts line. Line 171 then says "under it".
  - The Account column also renders without modes, yet it sits under "With modes, …".
- **LOW**, "the row of a worktree being made" siblings (F11): adopt now also resolves the row of an existing, already-local worktree it takes over, but these texts still describe only a worktree that is being made:
  - `internal/shuttleengine/accountkeeper.go:8` ("PickAccount is for a worktree that is being made on this machine")
  - `internal/shuttleengine/claudeengine/doc.go:83` ("PickAccount resolves a new worktree's row")
  - `internal/battencli/accountpick.go:1` (header "a worktree that batten or adopt makes in a hub"). This file also gained the drop of a row before the worktree is made.
- **LOW**, twins of F13's reworded "run's worktree up" wording left unchanged:
  - `pattern/PATTERN-landing.md:43` ("as the per-task lookup reads it from the landing run's worktree up") is the rule twin of the `docs/overview.md` sentence the fix rewrote.
  - `internal/hubgeom/beammodes.go:113,120,132` and `internal/boardengine/beammodes.go:22` say settings are read "from the … worktree up". `internal/beamcli/doc.go:60` says the same of the per-task lookup.

Everything else I checked agrees with the change set:
- the `PATTERN.md` entry against its background summary line;
- the way forward for a beam at the head of the chain, across the pattern background, `docs/reference/claude-accounts.md`, the change description and the `dobbyengine` doc;
- no other doc names the removed `account:` line.

Tool calls:
1. grep for adopt/account wording across docs and Go: my context lacked the sibling docs.
2. grep for the old column, entry-cell and retired-key wording: it lacked other mentions.
3. grep of package `doc.go` files for account and board-read wording: it had not seen them.
4. grep of `boardengine/doc.go` for "column": to find any other column list there.

No throwaway repository was created.
