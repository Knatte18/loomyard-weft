---
round: 2
entries:
  - key: guarded-symlink-replaceable-in-writable-directory
    status: closed
    finding: F10
    reason: "ecbbd60cf, 0710392e7 and d9799b1ca: probeScript in internal/tenting/tenting.go resolves each path link by link and reports it when any link's directory passes opens (writes, then the chmod branch), with the test, doc comments, summary bullet and refusal text updated as asked."
---
