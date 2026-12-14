# Let a tented session read the whole hub directory

Claude Code started in a linked worktree reads two `settings.local.json` files: the worktree's own, and the one in the main checkout's `.claude/`.
The shipped agent policy granted nothing on the main checkout.
So a session started under tenter from a task worktree stopped at Claude Code's "Settings Error" menu, with `EACCES` on the main checkout's file, and never began its work.

## What changes

- `internal/tenting/agentpolicy/grants.yaml` declares the placeholder `hub_dir` (kind `dir`).
  It names the hub directory, which holds the main checkout, the Bolt checkout and every task worktree.
  The policy grants `[read]` alone on `${hub_dir}`.
  No write grant changes, and every `read_only` and `forbid` entry keeps its force under that read.
  The hub directory holds no credential: lym's tokens stay in the per-user `lym-credentials` directory, which no grant reaches.
- `tenting.forAgent` fills `hub_dir`, when the policy declares it, with the Bolt checkout's parent, the directory the Bolt checkout lies directly in.
  The new constant `tenting.PlaceholderHubDir` names it, and the package and `shuttleengine` docs list it among the filled placeholders.
- `go.mod` requires tenter v0.5.1.
  Its `cli/testdata/lym-agent/grants.yaml` carries the same placeholder and grant, and lym's policy must parse equal to it.
  Its escape tests prove that the read of the hub reaches files in the main checkout and a sibling worktree,
  and that it lets no write to the main checkout through.

## Tests

- `TestForAgent` gains a row that pins the `hub_dir` value as the Bolt checkout's parent.
- `TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree` (tier 1, Linux) builds a real hub with two task worktrees.
  It approves the shipped policy and makes a check start from one task worktree.
  It asserts that the start reads the main checkout's `.claude/settings.local.json` and a file in the other task worktree, and writes neither.
  It skips where tenter lacks the namespaces or Landlock layer.
- `TestAgentPolicy_MatchesTenterLymAgentTestData` now compares against tenter v0.5.1's test data.

## Design decisions

- The hub directory is derived from the Bolt checkout path the start already holds, as `shuttleengine` derives it for its socket checks, rather than resolved again from the working directory.
- A hub's own copy of the policy under `_tenter/` is the operator's to update and approve; this change ships the new policy file only.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
