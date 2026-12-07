---
round: 1
entries:
  - key: redfirst-build-holds-no-gate-slot
    status: closed
    finding: F1
    reason: "0b109e125 and 4a94cade2: buildInWorktree holds one slot via holdBuildSlot (or an inherited one), runs under HolderEnv, releases it, and gateslot/doc.go lists it as a non-tier holder"
---
