---
round: 2
entries:
  - key: farm-rerun-releases-lease
    status: closed
    finding: F14
    reason: "07d1af62e and e9fd037e5 make rerunOnOwnSlots in internal/gatecli/budget.go take slots through acquireSlot (wait record, slots phase), set phaseRunning before rerunInSlots, keep the deferred releaseSlot, and carry the Pattern-Departure trailer."
---
