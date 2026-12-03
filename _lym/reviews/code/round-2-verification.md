---
round: 2
entries:
  - key: seed-child-removes-local-overrides
    status: closed
    finding: F1
    reason: "bc2bf9528 and 68a6b1113: writeRunSettings lays a named module's file it did not make over the settings through the new LayLocalOverride seam (wired in wire.go to layLocalOverride) and never records it as written, so it is never removed; doc.go, deps.go, TestSeedChild_RunSettings and the #378 summary section are updated to match"
---
