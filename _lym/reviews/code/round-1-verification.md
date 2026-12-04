---
round: 1
entries:
  - key: apt-recordings-dir-named-twice
    status: closed
    finding: F1
    reason: "737777684 adds farmkit.AptRecordingsDir, used by AptStandIn and recordedAnswer (and provision_test.go), and deletes farmserve's duplicate constants; 67861e174 updates the docs only"
---
