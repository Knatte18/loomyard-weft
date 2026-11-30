---
round: 1
entries:
  - key: set-non-text-value-retagged-truncates-int-key
    status: closed
    finding: F1
    reason: "19d7d6b20 (docs rewrapped by 7d5b3bb8d and 1214da6f7): scalarSetTag in internal/yamlengine/set.go keeps leafTag for a non-str resolved value on a non-null leaf, with the doc comments and both requested test rows in place"
---
