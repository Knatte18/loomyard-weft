---
round: 1
entries:
  - key: snapshot-zoneof-test-only
    status: closed
    finding: F1
    reason: "02041ce5b deletes Snapshot.ZoneOf, and internal/kwinplace/recordings_test.go calls zoneHolding on the grid desktop's tiles with the named window id"
  - key: desktop-config-key-literals
    status: closed
    finding: F2
    reason: "10d7d4b98 declares the three key constants in internal/desktophook/config.go and uses them in Categories, the KeyName calls, the tile loop and both --set texts"
  - key: kwinplace-doc-rule-for-others
    status: closed
    finding: F3
    reason: "c47100859 ends the second package-comment sentence of internal/kwinplace/doc.go at the placement flow and drops the rule for other packages"
  - key: contract-test-no-recording-compare
    status: open
    finding: F4
    reason: "02041ce5b and 16d5ecaae fix the apply test and load answer, but TestContract_TheRealKWinAnswersAsRecorded asserts only tile geometry, never the snapshot's tile padding or windows fields, even as present on its tiles lines"
---
