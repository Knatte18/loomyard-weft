# gate: keep a running test call when a poll follows an edit

An agent's `lym gate test` or `lym gate card-verify` call can answer `done: false` while its detached run goes on.
If the agent then edited a tracked file and ran the same command to poll,
the running call was abandoned and started over, and nothing had said that would happen.

A poll now joins a run that is still going, even when the tree has changed:

- The `done: false` answer carries `tree_changed: true`, says the result will be for the tree the run started over,
  and names `--restart`.
- The replayed result prints a stderr line saying the same. The exit code is the run's own.
- The new `--restart` flag on both verbs abandons a run over a changed tree and starts a fresh one.
  Over an unchanged tree it joins, so repeating the command with the flag keeps polling the run it started.

The help of both verbs, the package doc and `docs/overview.md` describe the join and `--restart`.
The stencils that tell agents to poll add only that a result whose stderr reports a tree change is for the earlier tree,
and to run the same command again for the current one.
The `gate test` help drops two examples to stay within its length cap.

Closes #416

## Design decisions

- Only a running run is joined across a tree change.
  A run that has ended is replayed only over the tree it recorded; otherwise the call starts a fresh one.
  An ended run has no progress to save, and replaying it would give an old exit code, 0 included, for untested code.
- A pass is now recorded green only if HEAD's tree is unchanged and the worktree is still clean when the pass is recorded.
  A run that survives an edit could otherwise record a pass over edited files for the clean start tree.
  This adds a `git status` read at that point, and applies to in-process runs too.
- `--restart` is not part of the words that identify a call, so it addresses the same run as the call without it.
- A run in the fixing phase never reports `tree_changed`, since the fixer is expected to change the tree.

## Limits

- A joined run reads the live worktree, so steps that start after an edit can compile the edited files.
  The "result is for the tree it started over" wording is then inexact: read such a result as not settled for either tree.
- The tree comparison covers HEAD's tree and the dirty paths, not file content.
  An edit to an already-dirty file raises no `tree_changed`, and `--restart` then joins the old run.
- An uncommitted edit made and undone before a pass is recorded goes unseen.

## To check by hand

- Ended run replayed over a changed tree (`joinable` in `internal/gatecli/detachfront.go`):
  confirm that an ended run is joined only when its recorded tree matches the current one.
- Green pass recorded after an uncommitted edit (`stillOnTree` in `internal/gatecli/green.go`):
  confirm that a dirty worktree records nothing.

## Merge danger

**Door:** two-way
**Blast radius:** gate
