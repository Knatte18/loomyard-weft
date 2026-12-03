---
round: 2
entries:
  - key: tier0-rows-hand-written-tmux-answers
    status: closed
    finding: F1
    reason: "e6d9926c7 and ef711d403 delete the FailedFirstListingIsReturned row, listErr and the header's listing, and the real-tmux test now kills the session and requires the failed first and session-wide listings with their call sequences; go vet is clean."
---
