```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed (F2, F4, F5's alternative, F6–F11) and report where a proposal is wrong or breaks something.

Findings:

1. **LOW.** Changed text: `internal/batcher/estimate.go`, the `MessageContext` and `TargetMessages` doc comments (F9).
   The proposal says both new meanings hold for every profile, and the sibling text says otherwise.
   `internal/batcher/template.yaml:12-13` still documents the `wide` profile as `message_context: 300   # context one message adds: its tool call and output` and `target_messages: 6   # messages per target a card edits`.
   The field docs now say the value includes "the session's own output that stays in context" and counts "model calls per target a card names".
   A `wide` or `cautious` user reads two definitions of one key, and the 300 value was never fitted to include session output (the calibration doc measured 6.9k a call with it).
   A sound form either says in the field docs that this is the quantity a profile's value stands for, however roughly it was set, or brings the `wide` comments into line.

2. **LOW.** Changed text: `internal/websterengine/runlevel_test.go`, the `TestRun_DoneOutcome` row "a finding an earlier record-batch warned on is not warned again" (F2).
   The proposal put the batch gate section's only run-level coverage into a row whose name describes warning dedup alone.
   A failure for a dropped `AppendBatchGateFailures` call reports under that unrelated name; the red-check output showed exactly this.
   The row name should also say that run end writes the batch gate section.

No finding for F4, F5, F6, F7, F8, F10 or F11.
For F7, the only `0.55` and `3.76k` sites were the ones changed, and the recomputed table rounds consistently.
Outside this lens: F8's "whole report" list still omits `need`, which was already missing before the fix.

Tool calls:
- One `grep` over `internal/batcher`, `docs` and `contracts/specs` for the coefficient descriptions: my context lacked `internal/batcher/doc.go` and any other sibling wording.
