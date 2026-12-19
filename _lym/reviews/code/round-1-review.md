---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/dobbyengine/template.yaml:8
    summary: The land_notice key comment's new exception, that a listed landing moves the line to the batched report, reads as covering the line of a run that ended without landing, which is a hand-back and always wakes the orch.
    fix: "In the land_notice comment at internal/dobbyengine/template.yaml:8, replace the clause starting with on wakes the orch at once and ending with that dobby's batched report by: on wakes the orch at once, but a landed run's line goes to the batched report of the dobby of the task's parent worktree when that worktree's beam.orch_wake_batched lists landing, and the line of a run that ended without landing always wakes the orch. Leave the rest of the comment unchanged."
---

### [LOW] The land_notice comment's batching exception covers lines it does not apply to

**Location:** `internal/dobbyengine/template.yaml:8`

**Issue:** The comment says `land_notice` governs the line posted once a run lands or ends without landing.
It then adds "on wakes the orch at once, unless the beam.orch_wake_batched of the task's parent worktree lists landing, which moves the line to that dobby's batched report".
Read as written, the exception applies to both lines.
`landNoticeClass` (`internal/dobbyengine/landnotice.go:207-211`) gives the line of a run that ended without landing the class `hand-back`.
`deliversBatched` (`internal/dobbyengine/reportflush.go:54-56`) never batches that class, so the line always wakes the orch, whatever `beam.orch_wake_batched` lists.
The overview (`docs/overview.md:2620`) and the orch role text state this correctly, so the key comment disagrees with them.

## Rejected

- The renamed `config_test.go` row, "the template defaults batch lym settles alone, so a landing notice wakes the orch", tests the resolved default and not delivery. The clause after "so" states a consequence. It does not claim the row checks delivery, and `TestReportFlush_LandingDelivery` pins delivery with the key empty, so I did not raise it.
- No reinterpretation ships with the default change. Under `PATTERN-config-layers`, a reinterpretation is needed only when a value's meaning changes. A hub base file is sparse, beam is not a seed-only module, and no code writes `orch_wake_batched` to a file. So a hub that never set the key resolves to the new default, and a hub that set it keeps its own choice. This matches the board entry's "in every hub" for every hub that never chose the old value.
- Merge danger `two-way`, blast radius `dobby`: the diff changes a template default and comment text. It changes no record format, no meaning of a setting and no data, and pushes nothing outward. Reverting the commit restores the old default.
- `haltsChangesLine`: this is a one-shot flagged line of `ReinterpretAutonomyTwoLevels` (`internal/dobbyengine/autonomyfold.go:212`), mailed once per hub behind its marker. It now states the shipped default correctly, and no test asserts its text.
