---
round: 1
entries:
  - key: approve-seam-literal-beside-constant
    status: closed
    finding: F1
    reason: "d60063012 passes ApproveSeamKey in place of the \"approve_seam\" literal in bouncerEntry's configRejectUnknown list (internal/shedrecipe/entries_bouncer.go:124); the only production literal left is the constant's declaration"
---
