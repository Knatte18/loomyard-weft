---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed PATTERN-fabric-core sentence points at a guard PATTERN-fabric-boundary names for the action, and that file names none per action: it lists kinds of guard and leaves each to the doc comment. The proposed doc.go wording, scoped to deletions, would skip the gated resets and the deletion exceptions, so it says each executor runs the gate or meets a guard its doc comment names."
---

## Changes

- F1, `pattern/PATTERN-fabric-boundary.md`: the sentence now covers only some ref, index, worktree and file primitives.
- F2, same file: the categories take in ref deletion, files below a host-resolved directory and a file in a stage directory, and the no-follow guard names a host-resolved directory.
- F3, `internal/fabricengine/destroy.go`: the doc comments of `removeStageIndex` and `removeTentFile` name their guard.
  Each stays one line, since the file-length ratchet refused the three added lines.
  `_lym/landing/summary.md` no longer says no code changed.
- F4, `destroy.go`: the doc comments of `unstageTree` and `removeStageDir` name a guard each caller holds.
  Beyond the proposal, the pattern's guard list now takes in a directory the caller just made, which `removeStageDir`'s failure path relies on.
- F4, from the self-check: `readHeadIntoIndex`'s doc comment names a worktree just added with no checkout, and the pattern's "nothing staged" example is gone.
- F5, `internal/fabricengine/doc.go` and `pattern/PATTERN-fabric-core.md`: neither says every executor runs the four checks.
- `_lym/landing/summary.md`: updated to match, and `lym loom validate-description` passes.

No test was added or changed, so there was nothing to red-check.
`lym gate test --guards ./internal/fabricengine` and `lym loom lint-comments` passed before the commits.

## Self-check

- fix-code-correctness, LOW (`PATTERN-fabric-core` points at a guard the boundary file does not name): fixed as differently worded from the lens's suggestion, naming both the kind and the doc comment.
- fix-code-consistency, MEDIUM (`readHeadIntoIndex` names a guard neither caller holds): fixed as proposed.
- fix-proposal, LOW (same `PATTERN-fabric-core` sentence): merged with the correctness finding, fixed.

The fix-proposal lens also noted, outside its scope and outside this change set, that `deleteSeededBoard` and `restoreSeededRecordsBranch` delete a branch on origin without the gate.
Both call `checkSeedPush` and then a leased delete.
The pattern's unchanged deletion bullet, with its three exceptions, does not name them.
I did not read `checkSeedPush`, and changed nothing for this.

## Disputed

None.

## Deferred

None.

## Rulings

None.
