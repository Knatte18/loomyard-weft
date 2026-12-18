Fixed: `TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove` failed because `lym beam root-drive b` exited 1 with "no reed session".
The beam's worktree had no reed session, and `orchcli` `stopOrch` returned the session error when listing strands.
`stopOrch` now treats a worktree with no reed session as having no tracked strand, so it reports `removed` false and the bring-down goes on.
Committed as `fix: orch bring-down tolerates a worktree with no reed session`.

`lym gate test --gate darn-write` passes after the fix (tier1, tier0 vet and tier0 guard). The comment lint was not run, since that gate lints no comments.

Left: nothing. The worktree is clean.
