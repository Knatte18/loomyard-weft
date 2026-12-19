---
round: 1
entries:
  - key: head-move-during-build-signs-wrong-tree
    status: closed
    finding: F1
    reason: "e704babd2 (wording bounded in 0c5b8d751): run re-reads HEAD after the release gate, signRelease returns errCheckoutMoved before signing and run returns nil; comments, doc.go, the stamp refusal and TestSignRelease rows match."
---
