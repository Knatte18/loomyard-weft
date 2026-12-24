---
round: 1
entries:
  - key: full-ref-name-never-attributed
    status: closed
    finding: F1
    reason: "6a6ae3051: refWrite.writes in forkcommands.go matches name == ref as well as the /name suffix, and TestAuditClusterRound has the update-ref refs/heads/probe row."
  - key: checked-out-branch-dropped-before-attribution
    status: closed
    finding: F2
    reason: "6a6ae3051 and c7bab4f1b: refChanges returns held branches flagged CheckedOut, judgeTarget fails them when a call run in the target writes them, worktree add derives the path branch, and docs and tests follow; a call the audit cannot place stays uncounted for a checked-out branch."
  - key: subagent-fork-opens-mark-before-self-check
    status: closed
    finding: F3
    reason: "efcfd0f96 and 970ec33da: IsForkSpawn returns false when agent_id is set, its docstring and claudeengine/doc.go say so, and the hook test has the agent_id input."
  - key: scratch-dir-name-repeated-literal
    status: closed
    finding: F4
    reason: "6a6ae3051: shuttleengine.ScratchDirName is exported and forkcommands.go uses it in placementOf and refPlacementOf instead of the literal."
---
