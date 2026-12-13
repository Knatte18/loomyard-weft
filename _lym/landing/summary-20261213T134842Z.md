# Halt a landing that changes a file an editor or direnv runs on open

An agent can write files that tools outside its confinement run when the operator opens or enters a directory:
a VS Code task marked `runOn: folderOpen`, VS Code workspace settings that name executables, a direnv `.envrc`, or JetBrains run configurations under `.idea/`.
A reviewer is an LLM that may be as compromised as the writer, and the operator trusts every folder they open, so neither review nor VS Code's workspace trust stops such a file once it lands.
Finalize now refuses to land one until the operator approves it from a host shell.

## What changes

- `internal/autorunfiles` is the one list of these files: `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea/`.
  `Touched` matches repository paths against it at any depth and without regard to case, so a nested `web/.vscode/tasks.json` counts and `.vscode/launch.json` does not.
  A newly found trigger file is one more entry.
- Finalize, after each lock-free merge of the parent, reads the change from the task's branch point to the task head.
  When it adds or changes a listed file, it halts before any parent-side merge, naming each file and the way forward:
  the operator reviews the files in the task worktree and runs `lym loom autorun-approve` there from a host shell, or removes the change to them; then `lym loom resume`.
  A deleted file needs no approval, and a parent that already holds the task's work is not checked.
- `lym loom autorun-approve` records the task head and the listed files it saw.
  It refuses inside a tent, and records nothing for a change with no listed file.
  The approval holds while no listed file differs between the approved head and the current task head,
  so a later parent merge-in passes and any later edit of a listed file halts again.
- The approval record sits under the per-user state directory, in `autorun-approval/<anchor hash>/approval.json` with its lock beside it.
  A confined session holds that directory read-only, so it cannot forge an approval.
  `PATTERN-lym-files` lists the directory with the other per-anchor state a confined session must not reach.

## Design decisions

- The confined sessions' policy does not yet hold these paths read-only.
  The shipped policy must parse to the same policy as tenter's own lym-agent test data at the required tenter version, so the `read_only` entries wait for that test data to change.
  They are filed as a follow-up note; until then the landing refusal keeps a planted file off the parent branch.
- No start check refuses a confined session whose policy leaves these paths writable: under the shipped policy it would stop every confined start until the entries land.
- The refusal is a plain halt, not a hand-back to the merge fixer, since only the operator can settle it.
- The approval binds to content, not to a commit: it compares listed files between the approved head and the current head, so the merge-in commit Finalize makes under the lock does not void it.
  For the same reason no teardown deletes the record: a stale record approves only files as the operator saw them.
- Bound: with confinement switched off, an agent session could run the approval verb itself; the record then protects nothing beyond the halt's notice.

## Tests

- `TestTouched` pins the matches: root and nested files, the `.idea/` directory at any depth, case, order and lookalikes.
- `TestFinalize_AutorunFiles` drives Finalize: no listed file lands; an unapproved file halts before any merge, naming only the listed files; a deleted file lands; an approval with the files unchanged since lands; an approval with a file changed since halts.
- `TestAutorunApproveVerb` pins the verb's refusal inside a tent, the record it writes, which leaves out a listed file absent from the worktree, and that it records nothing for a change with no listed file.
- `TestLandingDeps_EveryFieldPopulated` covers the new `AutorunApproval` field through its reflection walk.

## Merge danger

**Door:** two-way
**Blast radius:** landing
