---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The environment half is fixed. The extensions.objectformat check is not made, because go-git v5.19.1 already refuses a repository with that extension (repository_extensions.go, verifyExtensions), so those reads already fall back to git; with the check removed, a SHA-256 RefTips row still passed."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The fabricengine after figure is 5,831, not 5,422: the 5,422 row came from a farm run that skipped three tests for want of Landlock, so it did not compare with the 7,037 before figure. The figures are from local tier1 runs of the current tree with no test skipped."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Code round 1 fixer report

## What changed

- **F2:** the literals use `localHeadsPrefix`, `plumbing.HEAD`, `refGlobCharacters` and a new `reflogDirName`.
- **F3:** `readsInProcess` sends a process with a redirecting `GIT_*` variable to git.
  The list holds the review's five, plus `GIT_COMMON_DIR`, `GIT_GRAFT_FILE` and `GIT_SHALLOW_FILE`.
  No test covers the variables.
- **F4:** `refAt` answers "absent" only when `rev-parse --verify --quiet` exits 1.
- **F5, F6, F7:** the change description has current figures and a per-subcommand table with why each stays a git process.
  The census records no caller, so the table counts what lym's git runner started, the test rig's calls included.
- **F8:** a realign expires the board's reflogs in one `git reflog expire` run.
  The description lists the other write sequences examined.
- **F9:** the PATTERN bullet names the reads that now answer in process.
- **F10:** two `TestHasUnpulled` rows drive a history longer than the walk limit.
  The finding's direction was off: a walk answering false at the limit reports "unpushed", and one answering true skips the push.
  The rows catch each.
- **F11:** a linked worktree with per-worktree refs lists refs through git, and a per-worktree ref name resolves through git.
- **F12:** a branch checked out in several worktrees is listed by git.
- **F13:** `commitOf` refuses unclean ref paths, and the ancestry walk asks git where there are replace refs or a grafts file.
  No test covers the replace-ref or grafts hand-off.
- **F14:** the in-process walk runs only when a fetch refspec maps the upstream.
- **F15:** the stale sentence is dropped.

## Red checks

Each was run with the covered code broken, then restored.

- `TestHasUnpulled`, row "upstream remote has no fetch refspec": got false, wanted true.
- `TestHasUnpulled`, row "HEAD further ahead of upstream than a walk in process visits": failed with the walk answering false at the limit.
- `TestHasUnpulled`, row "upstream advanced past a long local history": failed with the walk answering true at the limit.
- `TestParity`, ref listing step: the linked worktree's `RefTips`, `BranchCheckouts` with `main` in two worktrees,
  `VerifyCommit` and `HasCommit` of `refs/heads/../heads/main`, and `VerifyCommit` of `refs/bisect/parity-both` each failed.
- `TestAdd_WiresAPairAndRollsBackAFailedOne`: `refAt` pointed at a directory that is no repository failed the test.
- `TestHistoryRewrites`: expiring only the first ref left `HEAD`'s reflog unexpired and failed.

## Verification

`lym gate test --guards` and a local tier1 run of the changed packages passed, the last ones over `internal/gitrepo` after the self-check fixes.
The comment lint and `lym loom validate-description` report nothing.
The census was taken before the self-check commit, which changes how per-worktree ref names resolve and otherwise only comments and a test.

The per-subcommand counts come from grouping the costkit census with `jq` and `awk`, a figure no `lym` verb reports.

## Self-check

- fix-code-correctness, MEDIUM, per-worktree ref name read from the main worktree by `commitOf`: fixed.
- fix-code-consistency, MEDIUM, the same `commitOf` defect: fixed, merged with the line above.
- fix-code-consistency, LOW, `HasUnpushed` and `HasUnpulled` doc comments omit the new hand-offs: fixed.
- fix-code-consistency, LOW, `ForEachRef` and `BranchCheckouts` doc comments omit the environment condition: fixed.
- fix-code-consistency, LOW, the `rev-list` row says "kept" for a partly moved read: fixed.
- fix-proposal, LOW, the `branch` and `tag` rows give no reason: fixed.
- fix-proposal, LOW, the `symbolic-ref` reason misses the `origin/HEAD` read: fixed.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
