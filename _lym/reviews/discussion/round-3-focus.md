---
round: 3
focus:
  - "D3 (decision-record.md near line 68), D9 (near line 166) and D12 (near line 220): with the hub's claude.account_letters list unset, or at its default, do `auto`'s candidates and D12's usable set cover every registered account? Settle it for a hub on `auto` with two registered numbers and no legacy number, against D2's registry."
  - "D1's walk (decision-record.md near lines 39-41): the walk's list update is committed in the hub-wide step (`walkHub`, internal/hubreconcile/walk.go near lines 145-157), while a worktree's beam.yaml rename is committed in the worktree (`reconcileWorktree`, near lines 346 and 406). Settle whether the record guarantees the list holds a letter before any rename writes it, including a walk whose hub-wide step is skipped."
  - "D1's entry rename: `boardengine.RewriteRunSettings` (internal/boardengine/runsettings.go near line 42) skips an entry whose `run_settings` is empty. Settle whether the record renames an entry that holds an `account` value and no `run_settings`."
  - "The tier0 and tier1 acceptance criteria for D1 and D3 (decision-record.md near lines 306-307): settle whether each names the measured case for the unset-list behaviour, the list-before-rename order and the entry holding only an `account` field."
  - "`## Open risks` (decision-record.md near line 302) against the added entries on config-version-skew: settle whether any Open risks line still hands Plan a choice that an added entry already settles."
---

Round 3 re-checks the text round 2's fixer changed.
Reviewers raise new findings only on changed hunks or on decisions the new text touches.
