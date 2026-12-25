# Discard what a landing batch's gate changes in tracked files

A landing batch that changes NuGet packages no longer halts because its own gate rewrote `packages.lock.json`.

The batch's test run works on a merged commit checked out with a detached HEAD in the leading run's worktree.
A package restore there can rewrite tracked lock files.
The checkout back to the branch refuses a worktree with uncommitted changes, so `Finalize` halted until someone cleaned the files by hand.
`gateChainCommit` now discards the changes to tracked files after each test run.

## Design decisions

- The discard follows every test run, not only the last.
  A rerun of failed tests refuses a dirty worktree, and that refusal would count as a failure of some run's work.
- `Fabric.DiscardDetachedChanges` refuses a worktree that is on a branch, so uncommitted work on a branch is never discarded.
  It goes through the existing checks in `destroy.go`.
- Any edit made by hand to a tracked file in that worktree while the tests run is discarded too.
  The worktree is checked to be clean before the first run, and the log names the paths put back.
- Untracked files are left alone, so a new, unignored file the tests leave behind still halts the landing and is named.
- A process that dies during the test run still leaves its changes, and the resume stops and names them as before.
- `landingParentTarget`, `parentLedgerKey` and `errNoParentPair` move unchanged to `landingparentpush.go`,
  which keeps `landingdeps.go` within its line limit.

The existing batch landing flow in `internal/loomcli` now has a test command that rewrites a tracked file.
The existing detach flow in `internal/fabricengine` covers the discard and its refusal on a branch.
No new top-level test was added.

Not tried by hand: a real `dotnet restore` in a landing batch.

## Merge danger

**Door:** two-way
**Blast radius:** landing
