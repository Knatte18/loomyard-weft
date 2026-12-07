---
round: 1
entries:
  - key: npm-lock-recording-no-contract-test
    status: closed
    finding: F1
    reason: "f2fc57ce6 replaces README.md with sources.txt, commits the vitest-workspace project and adds the tier1 TestNPMLockContract with -record-npm-lock; it compares package names without versions, as offline npm resolves ranges from its cache"
---
