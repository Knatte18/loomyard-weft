# Halt a landing that adds or changes editor or direnv autorun files

An agent can write files that an editor or direnv runs on its own when the operator opens or enters a directory,
and so run code outside every confinement the agent ran in.
Review is no barrier, since a reviewer is an LLM too.
With this change, `Finalize` halts such a landing until the operator approves the files.

- The new package `internal/autorunfiles` holds the one list: `.vscode/tasks.json`, `.vscode/settings.json`,
  `.envrc` and `.idea/`, matched at any depth and without regard to case.
  A newly found trigger file is one more entry.
  Code that an editor extension runs by design, such as `eslint.config.js`, is not covered.
- `Finalize` halts a change that adds or changes a listed file, naming each one; a deletion passes.
  It checks after the lock-free merge, and again after the merge under the parent lock,
  since that merge can run the conflict session.
- The new verb `lym loom autorun-approve` records the operator's approval.
  It refuses inside a tent, in a lym agent session and in a worktree with uncommitted paths.

## Design decisions

- An approval names the task head and the files listed there.
  It holds while it lists every autorun file of the change and none has changed since that head.
  When the change holds a symlink or a nested repository at a listed path, it holds at the approved head alone,
  since comparing paths does not see the content behind them.
- A file path's directory counts as well: a symlink or nested repository named `.vscode` appears in the diff
  under that name alone.
- The approval sits under lym's per-user state directory, outside every worktree. No teardown deletes it.
- These paths are not held read-only in an agent's worktree yet.
  The `grants.yaml` `read_only` entries wait for tenter's `lym-agent` test data to change.
  No check refuses a tented start whose policy leaves them writable, so the landing halt is the only barrier.
  The halt guards what lands, not the task worktree: until the read-only entries exist,
  a planted file can still run when the operator opens or enters that worktree, including to review it for approval.

## To check by hand

- Approval paths, `internal/landingshed/autorun.go` (`autorunStop`): confirm that an approval cannot cover
  a listed file its `paths` do not name, including a record left by an earlier task in the same anchor.
- Who can approve, `internal/loomcli/autorunapprove.go` (`autorunApproveCmd`):
  beyond the tent check, the only other refusal of a caller is when its strand-name environment variable is set.
  That is a guardrail against a mistaken call: an untented agent that clears the variable can approve.
- Index flags: a file marked `assume-unchanged` or `skip-worktree` can differ from the committed one
  while the worktree reads as clean, so the operator may review content other than what they approve.
  A marked and deleted autorun file is also left out of the halt and the approval.
- A symlink at a listed name that the parent branch already holds, such as `.vscode` pointing to a directory:
  a change to the link's target, under a path the list does not match, is not flagged.

## Merge danger

**Door:** two-way
**Blast radius:** landing
