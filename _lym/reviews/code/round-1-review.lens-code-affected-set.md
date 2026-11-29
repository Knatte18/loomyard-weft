```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what calls, reads, asserts or describes it, and report anything the diff leaves wrong.

**What each change reaches, and whether it is covered**

1. **The step-loop `closeStop` change and `handBackRefusedAttempt` (`drive.go`).**
   - The only caller is `run`. `closeStop`'s other callers: none.
   - The refusal envelope comes from `internal/shedverbs/step.go:274`: `KindBootstrap` with `arbiter_attempt` and no loop object. `step.go:299` is the busy kind, which `attemptHeld` already leaves out.
   - The existing test `drive_test.go:305` ("a step that refused the arbiter's attempt with a guard refusal…") asserts the actions, the settlers and `guardRefusal` in report 3. It still holds, because the rule now quotes `refusal.Error`.
   - The `doc.go` "Stops and halts" paragraph is updated.
   - `contracts/stencils/shed/shed-template-driver.md:127` describes the agent-driven driver, not the Go loop, so it is not forced.
   - Covered.
2. **`haltHandedBack` and the `CountAtRow` rule (`stopcount.go`).**
   - Callers: `recordHalt`, `withinLymBound`, and tests in `stopcount_test.go` and `stopidentity_test.go`.
   - The `CountAtRow` doc bullet and the `doc.go:92` paragraph agree with the new rule.
   - The `shedadapters/bouncer.go:296` "An escalation returns Awaiting, which is never counted" is about the bounce budget, a different count, so it is not affected.
   - Covered.
3. **`trackUnreadableFacts` (the facts-error branch of `settleStop`).**
   - Its class is `stopclass.ClassUnnamed`, whose doc ("a stop no other class names", `internal/stopclass/stopclass.go:44`) is consistent with the new use.
   - The `doc.go` sentence is added.
   - The `HaltFacts` doc (`internal/shedengine/status.go:139-140`) and `RecordHaltFacts` (`internal/shedengine/haltfacts.go`) hold for facts written on an Awaiting entry.
   - The readers in `loomcli/drivewiring.go:351` and `battencli/drive.go:378` pass `RecordHalt` through unchanged.
   - Covered.
4. **`openFoundStop` and `settledStopAt` with an unreadable stop record.**
   - Docs: the `openFoundStop` doc and `doc.go` are updated. The `Deps.StopRecord` comment is updated, but only in part (finding 1).
   - The Warn message in `loadStops` is now partly stale (finding 2).
   - Tests: the `TestGoDriver_BrokenHaltStores` rows are updated and added.
5. **Rule documents.**
   - No `pattern/` file, `PATTERN.md`, file under `docs/` or `contracts/`, or `_bolt` spec mentions the stop record, `halts_at_row`, `CountAtRow` or Awaiting counting. My grep found nothing, so no rule document is left stale.
   - The directive declares no PATTERN changes.
6. **Commit message and departures.**
   - No `Pattern-Departure:` trailer.
   - Three `Root-Cause:` trailers, each naming a defect the diff touches.
   - No `Loosened-Check:` trailer. The `halts_at_row` 1→2 row change is for the tests lens and the handler.

**Findings**

1. **LOW, consistency.** `internal/sheddriver/drive.go:174`, the `Deps.StopRecord` doc.
   - It now says an unreadable record "gives the found stop the identity the settle records last name at its key". It leaves out the two other outcomes: a new identity when no settle record names the stop, and none when the settle records are unreadable too.
   - So it tells the reader less than `openFoundStop`'s doc (`stopidentity.go:160-162`) and `doc.go:87-88`, which both carry the fallback.
   - Evidence: `drive.go:171-175` against `stopidentity.go:176-191`.
2. **NIT, consistency.** `internal/sheddriver/stopidentity.go:92`, `loadStops`.
   - Its Warn still says the record is unreadable and the driver is "starting a fresh one".
   - Now `openFoundStop` takes over the identity the settle records name and rewrites the record with it (`stopidentity.go:182-185`), so the message misdescribes what follows on that path.
   - Evidence: `stopidentity.go:90-94` and `stopidentity.go:176-186`.

Tool calls:
1. Grep over `.md`, `.go` and `.yaml` for docs and tests that describe unreadable records, refused attempts, Awaiting entries and `halts_at_row`. The manifest held only the files in `sheddriver`.
2. Grep for the readers of `arbiter_attempt` and the refusal, plus a read of `doc.go:55-100` and the `shed-driver` pattern entry. I needed the producer of the refusal envelope and the wider doc context.
3. Read the `drive_test.go` refused-attempt row, `stopclass`'s `ClassUnnamed` and the stencil's refusal lines. These assert or describe the changed behaviour and were not in the manifest.
4. Grep of `pattern/`, `PATTERN.md`, `docs/`, `contracts/` and `_bolt` specs for halt-count terms, to look for rule documents the diff might leave stale.
5. Grep for readers of `HaltFacts` and `RecordHalt` outside `sheddriver`, to find consumers of facts now written on Awaiting entries.
6. Read the `shedengine` `HaltFacts` doc, the fold that clears them, and `RecordHaltFacts`. This checks the contract for writing facts on an Awaiting entry.
