---
round: 1
entries:
  - key: planholdwrite-allowlisted-not-removed
    status: closed
    finding: F1
    reason: "08a981788 inlines the planHoldWrite body into WriteHold (holdwrite.go, slices import added), deletes it from ownerplan.go and its allowlist entry; no reference remains, b9fc2f42e pins the other-machine branch."
---
