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
    reason: "Gating the second read on the bool MarkBeam returns left a failed write unretried, since a resumed Beam-Up gets false. The second read now runs on every mark and writes only when no file of the beam sets a level and the dobby's state record holds no goal work."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Exported a function, RecordGoalWorkGoing, instead of the value, since both callers need the same write. start-goal calls it through a seam of its own, not inside TurnAutoOn, so TestStartGoal runs the real write while TurnAutoOn is recorded."
  - id: F11
    disposition: fixed-differently
    reason: "No halted row in TestStartGoal: the case needs a batten status record written by hand, which PATTERN-test-stand-ins forbids, and the message is not a critical case under the test economy rules."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer report, round 1

## What changed

- F1: `MarkBeamTurnsAutoOnUnderAnApprovedGoal` seeds the board with `UpsertTask`, `ApproveGoal` and `SetOwners`.
  It needed `boardkit.InstallReplay`.
- F2: `TestStartGoal` runs at tier 1 over its own `goalHub` registration with the real board, pair mark and config.
  `StartRun`, `ResolveAccount`, `TurnAutoOn` and `BringUp` are recorded, and `SetOwners` is wrapped to record and pass through.
  `TurnAutoOn` cannot run in a test binary, since it starts a lym child.
  Tier 1 of `beamcli` and `loomcli` together passed.
- F3: `SetOff` returns an error when the level does not read.
- F4: `SetOff` also answers true for an inherited off once the dobby's record holds goal work.
  The review's claim that a beam up before the approval has an empty record holds only for a beam with no live dobby; see Deferred.
- F5: see the disposition.
- F7: `readPullRequestSetting` shows `review` for a marked beam.
  The renderer is unchanged: a value the beam set itself shows in bold and names no file.
- F8, F9: `orch-role.md`, the `set-autonomy` row and `docs/overview.md` name the start-goal exception.
- F10: start-goal and Beam-Up record the goal work as going once they turn auto on.
- F11: an unmarked beam whose run does not run gets a way forward that says so.
- F12, F13, F14, F15: as proposed.
  For F13, two package-doc lines were merged or dropped to keep `doc.go` within its line cap.

Red checks, each broken and then restored:

- `TestBeamModes`, the pull request of a marked beam: failed with `off` set by root.
- `TestStartGoal/ASessionOverABeamSetBackToInheritAfterTheWorkBeganIsRefused` and `ASessionOverALevelThatDoesNotReadIsRefused`: the verb ran `auto` and `up`.
- `TestStartGoal/ASessionOverABeamWithAutoTurnedOffIsRefused`: the same.
- `TestRecordsFamily_BeamPairClosuresWriteTheirRecords/MarkBeamTurnsAutoOnUnderAnApprovedGoal`: autonomy unset with the write removed.
- The goal work assertions in that test and in `TestStartGoal/TheOperatorTurnsAutoOnAgain`: empty record with the write removed.

The other rows of `TestStartGoal`, and the retry path of F5, were not red-checked; no test covers the retry path.

## Self-check

- fix-code-correctness, MEDIUM, `SetOff` refuses a live self-driven beam nobody turned off (same as fix-proposal 1): deferred.
  `role-beams.md` now states the refusal.
- fix-code-correctness, MEDIUM, `BeamMode.PullRequest` doc stale: fixed as proposed.
- fix-code-correctness, LOW, the second read of F5 is not retried (same as fix-proposal 2): fixed with a change of my own.
- fix-code-consistency, LOW, `internal/beamcli/doc.go` still says a new beam has no level: fixed as proposed.
- fix-code-consistency, LOW, `GoalWork` type doc stale: fixed as proposed.
- fix-proposal, LOW, `SettingValue.SetBy` doc stale: fixed as proposed.
- fix-proposal, LOW, the rows for a beam that is up have no run record: disputed, `every fix worse`.
  A run record there is written by hand, which `pattern/PATTERN-test-stand-ins.md:18` forbids,
  and `TestCreate` in `internal/beamcli/create_test.go:321` covers that a live run is left alone.

All three lenses returned a report.

## Disputed

No review finding is disputed.

## Deferred

- Self-check, F4's rule: an orch's first `start-goal` on a self-driven beam that is up, with auto inherited off, is refused once its dobby has read the approval.
  So is its rerun after a failed auto write there.
  Nobody turned auto off in that case; the operator can run the verb from their own shell.
  The parent decides: keep this, which errs toward refusing, or key the refusal on a new record that auto came on under the goal.
  That record would no longer refuse over a level the operator set on by hand and then back to inherit.

## Handed to the parent

Nothing.

## Rulings

None reached this round.
