---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer report

The tier 2 gate over `reedengine`, `shuttleengine`, `pairteardown`, `websterengine` and `standalonestate` passed with no failure and no skip.

## Changes

- **F1:** `isPlainFileName` (`internal/reedengine/panebin.go`) guards both users of the strand GUID.
  `stageLaunchScript` warns and returns the composed line; `removeLaunchScripts` warns and skips the GUID.
  - `TestStageLaunchScript_WriteFailureDegrades` gained the `../escape` case.
    With the check disabled it failed: the payload was a source statement and `escape.sh` existed.
  - `TestLaunchScriptCleanup/TraversingGUIDDeletesNothingOutsideTheLaunchDirectory` is new, from the self-check.
    With the removal skip disabled it failed: `escape.sh` was deleted.
- **F3:** `Runner.guardedPaths` probes `<user state dir>/reed-launch`; `internal/shuttleengine/doc.go` lists it.
  No `MkdirAll` was added: the probe's contract (`internal/tenting/tenting.go`) judges a missing path by its nearest existing directory.
  The `standalonestate` import is allowed: `PATTERN-leaf-packages` limits only what that package imports.
  - `TestRunner_StartsSessionsInTenter` expects the path.
    With the guarded path altered, its hub case failed on the guarded-path list.
- **F4:** `reedengine.RemoveLaunchScriptDir` is the one remover, used by `Down` and by the gone branch of `endReedSession`.
  The anchor comes from `lymcwd.NamedWorktree` over the symlink-resolved hub path, so a gone worktree hashes as it did at launch.
  The anchor subpath is read from the records sibling (`internal/lymcwd/anchor.go`), which outlives a removed task worktree.
  - `TestEndSession_LoopHandOverAndGoneWorktree` asserts the strand's script goes.
    With the call removed it failed: the script was still there.
  - **Left open:** two cases still leak, listed under Deferred.
- **F5:** the change description names `standalonestate.Hash8`.
  It also states the F1, F3 and F4 behaviour with F4's two leak cases, and its blast radius is now `sessions`.
  `lym loom validate-description` passes.
- **F6:** the launch directory bullet in `pattern/PATTERN-lym-files.md` says a launch script is no record and takes no lock.
- **F7:** the control-character refusal names the launch directory only when it resolved, and otherwise gives the resolution error.
  For a GUID that is no plain file name it names only the strand removal.
- **F8:** the `standalonestate` package doc and file header cover `Hash8`.
- **F9:** the row is `module scratch file` over `.lym/reed/reed.json`.
  The red check showed that this row and `other module lock` passed with the `.lym` entry removed from `ClassifyViolation`:
  `git status --ignored` reports nothing for an absent file, and the fixture did not ignore `.lym/`.
  The fixture now ignores `.lym/` and creates both files; both rows fail with the entry removed.
  The doc comment of `ClassifyViolation` no longer names a reed launch script under `.lym`.

## Self-check

- fix-code-consistency, MEDIUM, scripts leak for a worktree removed with no later teardown: deferred.
- fix-code-consistency, LOW, `other module lock` row checks nothing: fixed.
- fix-code-correctness, LOW, the removal skip is untested: fixed.
- fix-code-correctness, LOW, refusal step useless for a non-plain GUID: fixed (same finding as fix-proposal's second).
- fix-code-correctness, LOW, subpath anchor leaks once the records sibling is gone: deferred (same finding as fix-proposal's first).
  The doc comment of `removeGoneLaunchScripts` states the bound.
- fix-proposal, LOW, subpath anchor leaks once the records sibling is gone: deferred.
- fix-proposal, LOW, refusal step useless for a non-plain GUID: fixed.

## Disputed

## Deferred

- **Launch directories that still leak** (self-check, part of F4's premise).
  The cases are a worktree removed with neither `Down` nor a later pair teardown,
  and a subpath anchor whose records sibling was removed along with the worktree.
  Each directory holds scripts with the hub's exported pane env variables.
  Closing both needs reed to record the anchor in each launch directory and sweep directories whose anchor is gone.
  The parent must decide whether to add that record and sweep, or accept the leftover;
  it depends on where the F2 ruling puts the scripts.

## Rulings
