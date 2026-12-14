# Let a tented session read the whole hub directory

Claude Code started in a linked worktree reads the main checkout's `.claude/settings.local.json` as well as the worktree's own.
The shipped agent policy granted nothing on the main checkout's files outside its `.git`,
so a tented session could stop at Claude Code's "Settings Error" menu with `EACCES` and never start its work.

The policy in `internal/tenting/agentpolicy/grants.yaml` now takes a `hub_dir` placeholder
and grants `[read]` on `${hub_dir}`, the directory that holds the prime, the Bolt checkout and every task worktree.
`internal/tenting` fills the placeholder with the Bolt checkout's parent directory.
`go.mod` moves tenter to v0.5.1, whose copy of this policy has the same placeholder and grant.

## Design decisions

- The grant covers the whole hub directory, not only the main checkout's settings file.
  A tented session can therefore read every file under it, the prime's and other task worktrees' included.
  The hub directory is expected to hold no lym credential: those live in `~/.local/state/lym/lym-credentials`,
  which this grant does not reach.
- No write grant changes, and the policy's `read_only` and `forbid` entries keep their force under the new read.

## Tests

- A new Linux test builds a hub with two task pairs and checks, under the shipped policy,
  that a start from one can read the prime's settings file and a file in the other worktree, and can write neither.
  It skips where tenter does not enforce namespaces or landlock.
- `TestForAgent` covers the value `hub_dir` is filled with.
- The `internal/tenting` tests now run under the hermetic git environment.

## To check by hand

- No existing hub gets the grant from this change: sessions read the policy in `_tenter/`, which no lym program writes.
  Add the placeholder and the grant to each hub's `_tenter/grants.yaml`, and approve it with `lym tenter approve`.
  tenter refuses a start on a changed policy until it is approved.
- The new test asks tenter what a start can read and write; it does not launch Claude Code.
  With the updated policy in place, start a tented session in a task worktree of a hub whose main checkout has
  `.claude/settings.local.json`, and confirm that no "Settings Error" menu appears.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
