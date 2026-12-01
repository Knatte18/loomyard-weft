---
round: 2
entries:
  - key: test-stand-ins-for-repo-modules
    status: closed
    finding: F1
    reason: "946a9fad6..852db560c (subjects at 71413204a, 7537207ba, 852db560c): the named stand-ins are gone, gatecli, farmlisten and farmserve drive the real listener and built server (pass-through wrappers only, testkit/farmkit shared), State.DownReason is table-tested in farmlisten, and rows with no usable route are removed under Loosened-Check trailers"
---
