---
round: 1
entries:
  - key: stopped-mail-reads-as-pending-revive-inject
    status: closed
    finding: F1
    reason: "1b228b099 adds LogEntry.RecordsInject, revivePending marks pending only on it and its doc says mail is no inject, TestRevivePending has the inject kind and the mail row, postedEvent is removed"
---
