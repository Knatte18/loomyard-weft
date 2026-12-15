---
round: 2
entries:
  - key: report-peer-param-breaks-callers
    status: closed
    finding: F14
    reason: "Card 07-farm-server-policy.md now lists TestAnUpdateThatArrivesBrokenIsGivenUp and leasedSession.checkCleanedUp as Edit targets (lines 50-51) and its Queue report paragraph (lines 117-123) states that an empty peer returns the whole farm unfiltered and that every existing call passes an empty peer with its assertion unchanged, naming all four call sites; no git fix commit touches the card, so I checked the file as it stands."
---
