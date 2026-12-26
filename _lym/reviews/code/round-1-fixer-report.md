---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both changes are in `internal/quarrycli/move.go`.

- F1: the Long text of `newMoveCmd` now says to name a scratch destination from the repository root, with `sub/.scratch/x.go` for a worktree anchored at `sub`.
- F2: the dangling-link refusal in `replaceFile` prints `filepath.Join(dir.Name(), name)`.
  Commit `1bc7c8929` holds F1 and F2.
- From the self-check: `moveLines` now prefixes each file error from the destination with `destination <path as the caller spelled it>`.
  Commit `9ad7310d6`.

No test was added or changed, so there was nothing to red-check.
`lym gate test --guards ./internal/quarrycli` passed after each commit's change.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: other file errors for a scratch destination named the path relative to the scratch directory. Fixed (commit `9ad7310d6`).
  The premise rests on `os.Root` putting the given name into its `PathError`, which `os/root_openat.go` in the Go source does; no test drove the new message.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
