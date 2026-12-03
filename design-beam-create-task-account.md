# A new beam may freeze the prime task account

`beam-create-task-account` · Task · bug, config, workspaces · running · Code-Burler-Review

## Seen (2026-12-03)

The board tidy after `account-orch` landed found one point that run left unverified:
in a test hub, a new pair started with a copy of the prime's `beam.yaml`, `task_account` included.
If `lym beam create` copies it the same way, a beam with no account of its own keeps the prime's value from its creation
and does not follow a later `lym claude account set` in the prime.
`docs/reference/claude-accounts.md` says such a beam follows the prime.

## Idea

Check whether `lym beam create` copies `task_account` into the beam's `beam.yaml`.
If it does, the beam leaves the key out unless the operator set one for it, so it reads the prime's.
