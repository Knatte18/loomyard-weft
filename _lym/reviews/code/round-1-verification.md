---
round: 1
entries:
  - key: test-toolchains-flag-name-declared-twice
    status: closed
    finding: F1
    reason: "8b74e6197 declares farmwire.TestToolchainsFlag in pairing.go, serveOptions registers it via TrimPrefix, and both gatecli test startServer sites use it with farmToolchainsFlag deleted; no other literal remains in Go code."
---
