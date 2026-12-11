---
round: 1
entries:
  - key: child-stat-before-derivation-resume-race
    status: closed
    finding: F1
    reason: "00a940525 adds judgeRun in dobbyreads.go (equal child status times around Read and Judge, maxJudgePasses bound, run left out via unreadableRunRecords.Fail), used by the first judgment and the code-tip re-judge (a failed re-judge keeps the first consistent pair), with the passes.go field doc and code comment updated; db29fc8ae keeps this."
---
