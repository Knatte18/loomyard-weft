```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for consistency with its surroundings (read-only).

**1. LOW: `internal/batcher/template.yaml`, `wide`/`cautious` weight comments (twin of the F9 rewording in `internal/batcher/estimate.go`)**
- The field docs now say `MessageContext` is "the context one model call adds", including the session's own output, and `TargetMessages` is "the model calls per target a card names".
- `template.yaml:12-13` still says `message_context: 300   # context one message adds: its tool call and output` and `target_messages: 6   # messages per target a card edits`. Line 27 repeats the first.
- F9's fix said the field docs should hold for every profile, since `wide` and `cautious` are meant as the same quantity. Their comments now disagree with those docs.

**2. LOW: `_lym/landing/summary.md`, "A batch gate red on unrelated failures leaves a record"**
- It still says the previous-batch line adds `batch gate=failed unrelated=…` "when the gate was red". `digestSummaryLine` now adds it only when the gate also lists unrelated failures (`RedOnUnrelated()`, the F11 change).
- It describes Master's progress trail as a `batch gate:` line only. It omits the new `earlier attempt's batch gate:` line, which the Master template and `RenderProgress` now carry.

**3. LOW: `internal/runplan/state.go`, `EarlierBatchGates` comment**
- It says "A record that replaces the batch's record carries them over, so the run keeps each one." `BatchState` is shared with Weaver, which replaces a terminal record at `internal/weaverengine/run.go:343` without carrying the field. Weaver also overwrites `Digest` at `resume.go:510`.
- Only webster's two replacement sites (begin-batch and recover-batch) carry it. `weaver-template-batch.md` never asks for `batch_gate`, so no behaviour is expected to break; the sentence just claims more than the code does. Narrowing it to say which implementer carries the field would be enough.

I found no other disagreement among the Master and implementer templates, `doc.go`, the summary section lead-in and its tests, the `Run`, `appendRecordedSections` and `RenderProgress` comments, and the calibration figures (0.54, the after-estimates and the 48k).

Tool calls (2 of 6):
- `sed`/`grep` over `internal/weaverengine`: my context had no Weaver code showing how it replaces batch records.
- `grep` over `docs`, `contracts` and `internal` markdown and YAML for batch-gate and coefficient wording: my context did not show the Weaver batch template or whether other documents repeat these statements.
