---
round: 2
entries:
  - key: ideengine-checks-missing-builder
    status: closed
    finding: F22
    reason: "No fix commit yet, read from the uncommitted _lym diff: card 2 (02-workspace-builder-seam.md) adds both checks to Edit, installs &Workspace in every check the HubWorkspacePath|BeamWorkspacePath grep hits but resetPrimeEditorState, replaces the hand count with that grep, and marks the beam check unverified."
  - key: flow-failed-read-and-stop-have-no-way-out
    status: closed
    finding: F21
    reason: "No fix commit yet, read from the uncommitted _lym diff: card 8 keeps read errors in AddVerdict, rolls back on a failed origin record read with its wrapped text and test rows; card 11 gives ActionHubTeardown a non-nil cause for refusal, stop, failed read and failed action, with a TestCloneFlow row."
  - key: worktree-seam-kit-adds-stand-in
    status: closed
    finding: F23
    reason: "No fix commit yet, read from the uncommitted _lym diff: card 3 makes WorktreeSeamRecorder a pure recording wrapper, runs the fabriccli test over the real heddleengine.Seam{}, keeps fabricengine's fake in Edit cut to its refusal as the inner seam, and states both unverified items."
  - key: workspace-builder-test-stand-ins
    status: open
    reason: "Maps to F24, which the fixer report disposes as a ruling and which is not among the findings listed as fixed (F21, F22, F23), so this check does not rule it closed."
---
