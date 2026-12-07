---
round: 1
entries:
  - key: cross-hub-request-skips-creel-trust
    status: closed
    finding: F1
    reason: "a86b59df2 and c6c922da2: turnOnRemoteControlForStrand refuses another hub unless the caller's role is exactly orch and HubTrusts finds its repository in the target hub's creel.trusted_hubs, before anything is queued; the untrusted-hub test row is added"
---
