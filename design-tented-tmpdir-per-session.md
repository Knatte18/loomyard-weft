# Key a tented session TMPDIR per session and clean it up

`tented-tmpdir-per-session` · Task · enhancement, shuttle

Depends on: [`tent-account-dir`](design-tent-account-dir.md), [`strand-identity-tent-check`](design-strand-identity-tent-check.md)

## Seen

Run `tenter-placeholders-state-probe` (2026-12-11) gives each tented start the TMPDIR placeholder as a session directory under lym's temp root.
That directory is keyed on the worktree root, so every start from one worktree shares it, and no sweep removes it.
A revival rebuilds its tenter line from a stored line and knows no session identity, so it could not key on a session.
The run's parent accepted the per-worktree directory as a ruling.

## Idea

Key the directory per session once a revival can reach a session key, such as the strand GUID a run start records.
Remove the directory when its session ends or its worktree is torn down.
