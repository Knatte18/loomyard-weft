---
round: 2
entries:
  - key: fabric-test-code-net-growth
    status: closed
    finding: F1
    reason: "4c9b1bf3b, 32aeeb3c4 and 5899f0ed2 leave the _test.go numstat over the three fabric packages at +2649 -2685 (net -36), and 4c9b1bf3b lists each cut test with its holder"
  - key: takeoverrun-not-parallel-comment-incomplete
    status: closed
    finding: F11
    reason: "4c9b1bf3b, 32aeeb3c4 and fbeea2b65 make the comment above TestTakeOverRun name the run-records paths, run locks, both package hooks and the pause gate"
---
