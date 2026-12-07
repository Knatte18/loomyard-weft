---
round: 1
entries:
  - key: held-notice-batched-without-autonomy-level
    status: closed
    finding: F1
    reason: "d7f4ec414: batchHeldNotice in wait.go batches only when the autonomy-route row at m.deps.Level(item.Slug) is VerdictLym, else the caller mails the orch; stopclass is imported and the doc comment names the condition"
---
