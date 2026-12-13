# Let a tented Claude session read the main checkout's .claude settings

`tent-prime-claude-settings-read` · Task · bug, shuttle, claude

Depends on: [`tent-git-shim-broker`](design-tent-git-shim-broker.md)

## What was seen

On the sandbox hub `lyt`, the darn writer of `dummy-r2-greet` never started under `lym tenter`.
Claude Code stopped at its "Settings Error" menu:
`/home/knatte/Code/lym-test-LYMHUB/lym-test/.claude/settings.local.json` could not be read, `EACCES`.
That path is the prime's, the main checkout of the repository the task worktree is linked from.
Claude Code started in a linked worktree reads the main checkout's `.claude/settings.local.json` as well as the worktree's own,
and the shipped agent policy grants nothing on the main checkout's `.claude`.
The file holds the settings lym writes there: plugins, permissions and effort, no secret.

## Change

- The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, takes tenter's new placeholder `main_checkout`
  (kind dir: the main checkout of the worktree's repository, holding `${git_common_dir}` as its `.git`)
  and grants `[read]` alone on `${main_checkout}/.claude/settings.local.json` and `${main_checkout}/.claude/settings.json`.
  It grants nothing else under the main checkout.
- The policy must stay equal to tenter's `cli/testdata/lym-agent/grants.yaml` at the version `go.mod` requires.
  tenter v0.5.1 adds these grants; this task bumps `go.mod` to v0.5.1, and fills `main_checkout` where lym fills the other placeholders.
  If v0.5.1 is not tagged when the run reaches its bump, the writer asks ly:orch.
- A test checks that a tented Claude start from a linked worktree has read on the main checkout's settings files
  and no write there.

## Out of scope

The tent's other grants, and `lyt`'s own `_tenter`, which ly:orch updates after the landing.
