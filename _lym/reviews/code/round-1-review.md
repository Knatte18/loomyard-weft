---
verdict: APPROVED
---

The range `48e9d451e..HEAD` holds one commit, `c94f7d7c5`, which deletes `Fabric.warpWorktreeDirty` and its doc comment from `internal/fabricengine/pull.go`.
It takes the removal option of the entry's `## Idea`, and no hunk falls outside it.
All four lenses returned no finding, and the handler's holistic review adds none.

Focus entries, each driven:

- Equivalence with the surviving read.
  `pullSteps.readWarpDirty` (`internal/fabricengine/pull.go:438`) reads `reader.dirty(scopeTracked, s.f.warpPath)`, the same tracked-only status query (`dirtiness.go:52-56`, `snapshotread.go:154`) at the same path, with the same error wrap.
  `pullCodeNext` (`internal/fabriccore/pull.go:348-351`) asks for `FieldWarpDirty` and stops on a dirty warp or a failed read before every `ActionResetHard` it emits (lines 357, 385, 391).
  Not a defect.
- References.
  The only hits for `warpWorktreeDirty` outside `_lym`, `.lym` and `.scratch` are two recorded grep commands in `docs/research/loom/darn-writer-anatomy-2026-11-08/calls.tsv`, which is measurement data.
  The removed comment's point that untracked files are no reason to refuse lives on in the `scopeTracked` doc (`dirtiness.go:23`), in `readWarpDirty`'s doc and in `ErrWarpDirty`'s doc (`pull.go:73-76`), which limit the refusal to tracked changes that ResetHard discards.
  Not a defect.
- Dead helpers and the reachability complaint.
  `worktreeDirty` and `scopeTracked` keep production callers across `internal/fabricengine`; `fmt` stays used in `pull.go`; `go vet ./internal/fabricengine` is clean.
  The guard's allowlist names no entry for the removed method, so no stale entry fails it.
- Root cause.
  The entry is labelled `enhancement` and asks to remove an uncalled method or give it a caller; it names no wrong behaviour to fix, so the commit needs no `Root-Cause:` trailer.
- Change description.
  Its claims hold: pull's refusal is unchanged with the same tracked-only scope, the helpers keep other callers, and the design decision's reason matches the shared reader.
  `two-way` fits a deletion of an unexported, uncalled method that changes no record, config, data or push, and `fabricengine` covers what the diff can break.
  It names no tooling outside the repository's own subject.

## Rejected

- The removed doc comment's untracked-files rationale is lost: the surviving docs on `scopeTracked`, `readWarpDirty` and `ErrWarpDirty` already carry the tracked-only scope and its reason.
- `pullSteps.readWarpDirty` has no engine-level test against a real repository (code-tests lens note): the gap predates the diff, which changes no behaviour, and the rule side is pinned in `internal/fabriccore/pull_test.go`.
