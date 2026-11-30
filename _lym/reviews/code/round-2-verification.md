---
round: 2
entries:
  - key: pane-cap-key-name-declared-twice
    status: closed
    finding: F8
    reason: "2b7b6b6be declares reedengine.PaneMemoryMaxKey and keys the Categories entry with it, deletes gatecli's const block, and carriedCapKillLine names the key via reedengine.ConfigSpec().Name and that constant; go vet of both packages passes"
---
