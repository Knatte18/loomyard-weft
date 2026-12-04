---
round: 1
entries:
  - key: project-references-sent-as-packages
    status: closed
    finding: F1
    reason: "bba64066c and febec1063: worktreePackages in internal/farmlisten/dependencies.go skips dependency names of project-type entries per target, still reads project libraries' package ranges, and TestWorktreeDependencies covers it and passes"
---
