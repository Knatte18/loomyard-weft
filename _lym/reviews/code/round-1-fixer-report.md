---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1:** the five stencils the review names now say that a sandbox hub still refuses a run a write of its `creel` config.
  The two templates and burler's review format say the hub orch or the operator applies that write from the prime worktree.
  The two review rubrics make such a write a finding, in the same bullet.
  The review left a test pin unverified: a search of the tests found none on these lines,
  and `./contracts/stencils` and `./contracts/specs` pass.
- **F2:** the creel exception is now stated in the creel template comment, the `creelconfig`, `boardcli` and `boardengine` package docs,
  the two comments and the warning string in `internal/boardengine/outsidesteps.go`, and the board skill.
  The board skill states it as a separate sentence.
- **Red-check:** `TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun` and `TestFileRaddle/APartWhoseBodyNamesARefusedStepWarns`
  had their expected warning changed before the source was.
  Both failed against the old string with a warning mismatch, and pass after the source edit.

Gate: `./internal/boardengine`, `./internal/boardcli`, `./internal/creelconfig` and `./internal/configcli` pass at tier0.
`lym loom lint-comments` passes.
The one edit made after that gate run rewraps a comment in `internal/creelconfig/doc.go`, and the package builds.

## Self-check

No fork reported a finding.

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

The `fix-code-consistency` fork noted one thing outside this change set, left as it is:
the refusal at `internal/configcli/hubwide.go:85` suggests listing the hub in `creel.sandbox_hubs` even when the module written is `creel`,
which listing would not permit.

## Disputed

None.

## Deferred

None.

## Rulings

None.
