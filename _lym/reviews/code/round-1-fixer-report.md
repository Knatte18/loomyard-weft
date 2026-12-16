---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F4 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- **F1** (`ad9bba802`): `internal/unusedimports/step_integration_test.go` now builds its fixture in the prime worktree of `hubforge.CopyHub(t, hubforge.Shape{Anchor: "."})`.
  `Step.Build` is a counting wrapper over the real `gatecli.BuildWorktree`.
  The kept row's build command rewrites `Lib/Old.cs` and passes, the put-back row's rewrites it and exits 1, and the no-build row keeps `Build` nil.
  The put-back note is asserted against the real error text, `gate.build exited 1`.
  The unverified fact in the fix, that the prime worktree stays clean for `verifytree.DirtyPaths` after the fixture commits, held: the kept and put-back rows ran and their `git status` matched before and after.
  Red-check: `TestStepRun` through `lym gate test --tier 1 ./internal/unusedimports -- -run TestStepRun`.
  With the put-back after a failed build removed from `Step.Run`, `ARemovalThatDoesNotBuild_IsPutBackWithANote` failed and `TestStepRun` failed.
  The restore left `git diff` holding only the F6 change.
- **F2** (`669dd928a`): `gateslot.buildKey` is now the exported `gateslot.BuildKey`, with its uses in `keynames.go` and `config.go` updated, and `gatecli`'s `buildKey` aliases it.
- **F3** (`0f08e3db3`): `sourceformat.dotnetProgram` is now the exported `DotnetProgram`, and `internal/unusedimports/remover.go` uses it with its local constant deleted.
- **F5** (`c2c2fc3b5`): `internal/unusedimports/doc.go` now bounds the claim: the step puts back every tracked file it or the build changed, and leaves an untracked path git does not ignore.
- **F6** (`902e9dd51`): `Step.Run` calls `s.putBack(repo, nil)` after a failed `s.putBack(repo, removed)` and returns `errors.Join` of both errors.
  No test covers that branch: the finding is not a coverage gap.
- **F7**: `_lym/landing/summary.md` now reads `**Blast radius:** gate`, and `lym loom validate-description` accepted it.
  The record lies under `_lym`, so the change is not in a commit of mine.

Gate: `lym gate test --guards` over `./internal/unusedimports ./internal/gateslot ./internal/gatecli ./internal/sourceformat` passed, and `TestStepRun` ran and passed in tier 1 with real `dotnet`.
`lym loom lint-comments` passed after one rewrap of the `doc.go` text.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It noted that `internal/sourceformat/step.go:55` makes the "leaves the worktree as it found it" claim; that is outside this review and unchanged.
- fix-proposal: no findings.
  It could not check how the platform shell treats the `printf` and `exit` of the F1 build commands on Windows; that is speculation, not a finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
