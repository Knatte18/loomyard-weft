---
round: 2
entries:
  - key: outsider-mark-fails-open-on-verdict-write-failure
    status: closed
    finding: F17
    reason: "No fix commit names F17 since the record lives under the _lym link; decision-record.md D5 lines 133-137 now write verdicts before any issue text or board write and refuse with no output on a failed write, and acceptance line 355 adds the boardcli `intake list --full` row."
---
