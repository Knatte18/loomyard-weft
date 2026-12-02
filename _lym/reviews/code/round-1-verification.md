---
round: 1
entries:
  - key: pacing-keys-named-bare-in-reference-doc
    status: closed
    finding: F1
    reason: "Commit 08720e403 writes every claude.pacing key in full under Admission, Order and Settings in docs/reference/claude-accounts.md; no bare key remains."
  - key: window-name-literals-beside-constants
    status: closed
    finding: F2
    reason: "Commit 8928340e9 makes accountWindows, statusLineWindowLengths and statusBarWindowLabels in accountverbs.go use fiveHourWindow and sevenDayWindow; the only literals left are in forecast.go's constants and in comments."
---
