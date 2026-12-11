---
round: 1
entries:
  - key: missing-config-worktree-refuses-launch
    status: closed
    finding: F1
    reason: "a8aba4d51: dotgit Geometry.ProgramPaths leaves out a missing config.worktree unless the common config turns extensions.worktreeConfig on, guardedPaths uses it, and the hub row of TestRunner_StartsSessionsInTenter pins that the path is not probed"
  - key: restart-stops-session-before-engine-path-probe
    status: closed
    finding: F2
    reason: "a8aba4d51: RunState.GuardedPaths is written by all three launch records and probed by TentingChanged and tenterAcceptsRestart before any stop; a6a10c70d documents that a newly resolved account or an old record is probed only at the restart's launch"
---
