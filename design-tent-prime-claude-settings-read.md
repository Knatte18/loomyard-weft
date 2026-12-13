# Let a tented session read the whole hub directory

`tent-prime-claude-settings-read` · Task · bug, shuttle, claude

Depends on: [`tent-git-shim-broker`](design-tent-git-shim-broker.md)

## What was seen

On the sandbox hub `lyt`, the darn writer of `dummy-r2-greet` never started under `lym tenter`.
Claude Code stopped at its "Settings Error" menu:
`/home/knatte/Code/lym-test-LYMHUB/lym-test/.claude/settings.local.json` could not be read, `EACCES`.
That path is the prime's, the main checkout of the repository the task worktree is linked from.
Claude Code started in a linked worktree reads the main checkout's `.claude/settings.local.json` as well as the worktree's own,
and the shipped agent policy grants nothing on the prime.

## Change

The operator decided (2026-12-13) that a tented session may read the whole hub directory and write only what it writes today.
The hub directory holds no credential: lym's tokens live in `~/.local/state/lym/lym-credentials`, which stays closed.

- The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, takes tenter's new placeholder for the hub directory,
  the directory that holds the hub's prime, its `_bolt` and every task worktree,
  and grants `[read]` alone on it.
  No write grant changes, and every read-only and `forbid` entry keeps its force.
- lym fills the placeholder where it fills the policy's other placeholders.
- The policy must stay equal to tenter's `cli/testdata/lym-agent/grants.yaml` at the version `go.mod` requires.
  tenter v0.5.1 adds the placeholder and the grant, named in ten:orch's reply to ly:orch; this task bumps `go.mod` to v0.5.1.
  If v0.5.1 is not tagged when the run reaches its bump, the writer asks ly:orch.
- A test checks that a tented start from a linked worktree can read the prime's `.claude/settings.local.json`
  and another worktree's file, and can write neither.

## Out of scope

The tent's write grants, and `lyt`'s own `_tenter`, which ly:orch updates after the landing.
