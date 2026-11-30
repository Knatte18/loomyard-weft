---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "retiredFlag takes a local flag that flagRetiredValues sets when path is configengine.LocalFile(worktree.Anchor, beamsetting.Module), and beamSetCommand renders `lym config beam --layer local` for it. The local-file rows of TestReinterpretAutonomyFull, TestReinterpretPerTaskSettings and TestReinterpretPullRequestModes expect that text."
  - id: F2
    status: resolved
    answer: "The fixed-differently step stands. dobbyengine.CarryAutonomyFull rewrites a local-layer unattended to full through configengine.Set on LayerLocal in each non-prime worktree, then flags every worktree where unattended still decides the value, the prime and a tracked worktree file included. hubreconcile.carryAutonomyFull runs it behind geom.carriedMarker(AutonomyFullReinterpretationID) beside carryBeamTaskSettings in walkHub. TestEnsure_RenamesUnattendedInThisMachinesLocalFilesOfAMarkedHub pins a second machine's walk with the board marker present. Leaving a tracked file unflagged when a local full masks it is sound, since beam.yaml loads there."
  - id: F3
    status: resolved
    answer: "_lym/landing/summary.md now reads `**Blast radius:** hub`, and its migration section says every machine of a hub that holds unattended must take the new build together."
  - id: F4
    status: resolved
    answer: "TestCarryMovedRunSettings_RenamedBeamValuesAreRewritten has a both_keys row asserting run_settings {pull_request: trail, autonomy: full} and the mailed renames in order, pull_request first."
  - id: F5
    status: resolved
    answer: "role-autonomy.md settles a notice reading unattended as full, and the read triggers in role-autonomy.md and orch-role.md name any autonomy: value other than false, so an orch whose own autonomy is off still reads the line."
  - id: F6
    status: open
findings:
  - id: F1
    carries: F6
    severity: LOW
    class: scope
    location: docs/research/bolt-readme-settings-study.md:57
    summary: "The parent ruled this in scope, but the fixer gave no disposition and the diff leaves docs/research/ naming the level unattended. bolt-readme-settings-study.md:57 lists the levels `off`, `on`, `unattended`. orch-unattended-rules.md:7, :12, :21 and :32 use unattended as the level's name. The board entry renames the level everywhere, the docs included."
    fix: "In docs/research/bolt-readme-settings-study.md:57, change `unattended` to `full` in the level list. In docs/research/orch-unattended-rules.md, rename the level to `full` where unattended names the level: line 1 (\"Unattended autonomy\" becomes \"Full autonomy\"), line 7 (`beam.autonomy: unattended` becomes `beam.autonomy: full`), line 12 (\"unattended autonomy\" becomes \"full autonomy\"), line 21 (`unattended` becomes `full`) and line 32 (`unattended` becomes `full`). Keep the file's name, and leave alone each use elsewhere in docs/research/ that means plainly no operator present. Then drop the design-decision bullet in _lym/landing/summary.md that says dated research documents under docs/research/ keep the old name."
---

### [LOW] docs/research still names the level unattended

**Location:** docs/research/bolt-readme-settings-study.md:57

**Issue:** This carries prior F6, which the parent ruled in scope as work the task's record already asks for.
The fixer report gives it no disposition, and the research documents still name the level `unattended`.
bolt-readme-settings-study.md:57 lists `off`, `on`, `unattended`.
orch-unattended-rules.md uses `unattended` as the level's name at lines 1, 7, 12, 21 and 32.
The change description still claims dated research documents keep the old name.
The board entry makes no such exception.

## Rejected

- `CarryAutonomyFull` leaves the prime's local file as it is and only flags it.
  The mailed flag names the `--layer local` way forward, and the fixer report gives a reason for the choice.
  This round raises new findings only at BLOCKING, and this is not one.
- `CheckLocalValues` passes `local=false`, so its refusal names `lym config beam --set` without `--layer local`.
  It checks a run_settings document or a write before it lands, and its refusal already points at the task's run_settings.
  This is no BLOCKING defect.
- `LoadConfig` now stacks the layers a second time to find the layer behind a refused value.
  `StackLayers` reads the same files the load just read and logs nothing, so the only cost is the extra read.
