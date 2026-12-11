# Card 6 — squash-event-kind

**Create:**
- `plan:internal/hubevents#KindBoltSquash` -> `const KindBoltSquash = "bolt-squash"`

**Uses:**
- `internal/hubevents#KindReportFlush`
- `internal/hubevents/doc.go`

**Intent:** Add D8's event kind to the const block of the kinds the dobby records in `internal/hubevents/event.go`, after `KindReportFlush`, with the comment that it is an attempt of the dobby's daily squash of the board branch's history and that its what names the outcome, the folded groups and the tips.
The kind joins neither `importantKinds` nor `routineKinds`, so the actor rules judge its importance, as they do for every dobby kind those lists leave out.
A constant carries no behaviour of its own: the dobby's squash job, which records it, has its test assert the kind on every line.

**Commit:** 6: Name the event kind of the board squash
