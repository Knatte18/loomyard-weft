---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed run of the prime dobby's start step has no seam: the only exported entry of dobbyengine is Run, which loops with real spawns, and the start step is the unexported daemon.startReady. The fix's stated fallback was made instead: the test keeps its placement assertions and its doc comment says the start rule `released` reads exactly those two fields and that no start runs."
  - id: F5
    disposition: fixed
---

# Fixer-report, round 1

All five changes are in commit `beamcli: fix F1, F2, F3, F4, F5`, one commit because the findings share `rootdrive.go`, `stop.go` and the change description.

## Changes

- F1: `orchcli.CallerInOrchPane(location)` is new in `internal/orchcli/stop.go`, wired through `wireHostCLI` as `BeamDown` is, over the method `callerBelowOrchPane`.
  It loads the orch state, finds its strand among reed's strands with `trackedStrand`, and reports `callerInPane(strand.PanePID)`; `ErrNoSession`, an untracked strand and a nil `callerInPane` read as not in the pane.
  `rootDrive` calls it before `BeamDown` and returns a nil result with the proposed refusal, naming `lym beam root-drive <slug>` from outside the pane as the way forward.
  The refusal is in the `rootDriveCmd` Long list and the `# root-drive` section of `internal/beamcli/doc.go`, and in the change description's refusal list.
  A table test, `TestCallerBelowOrchPane_ReadsTheTrackedStrandsPane` in `internal/orchcli/beamdown_test.go`, pins the three outcomes.
  Red-checked: with the return made `false && …`, the row "a caller below the tracked strand's pane" failed with `callerBelowOrchPane() = false; want true`, run through `lym gate test --tier 0 ./internal/orchcli -- -run TestCallerBelowOrchPane`; the line was restored and `git diff` showed only the intended change.
  No test drives the refusal through `rootDrive`, since it needs a live orch pane; the refusal is not red-checked at that level.
- F2: `judgeRootDrive` calls `boardengine.IdentityRefusal()` after `machinename.ReadIdentity()` and returns its error wrapped with `lym beam root-drive:`; the later `EnsureIdentity` stays.
  The change description names this refusal.
- F3: the `stopCmd` Long text gains `So does a worktree with no reed session.`
- F4: see the disposition's reason.
  The change description's Tests line now says the test runs no start.
- F5: the change description gains the bullet on the shared bring-down; `lym loom validate-description` answered ok after the last edit.

Gate: `lym gate test --guards ./internal/orchcli ./internal/beamcli` passed in tier0, vet and the guards of tier0 and tier1.
`lym loom lint-comments --base b9ef024ac6c600b3a9c4b1d3b16606354026fe88` answered ok.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency: returned no findings.
- fix-proposal: returned no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
