```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I traced its callers, tests, docs and rule documents and checked which of them the diff leaves wrong.

**Per change, the set found, and whether it is covered**

- **`battencli.HubSlots` counts parked runs by the slot rule; new `parkedHoldsNoSlot`.**
  - Caller `internal/beamcli/dobbydeps.go:559`: unchanged signature, covered.
  - `TestHubSlots`: rows added, and every row now resolves the pair. Covered.
  - `HubSlots` doc comment: updated, covered.
  - `dobbyengine/doc.go:131` "same rule" bullet: added, covered.
  - The `Deps.HubSlots` seam doc in `internal/dobbyengine/loop.go:166-167` is **not covered** (F1).
  - `PATTERN.md` and `pattern/`: nothing binds this.
- **New exported `dobbyengine.ParkedHoldsNoSlot`.**
  - Its only caller is battencli production code, so `PATTERN-test-only-code` holds. Covered.
  - Its comment names the config key in full form (`beam.hub_max_runs`), per `PATTERN-config-key-names`. Covered.
- **`resumeParkedRuns` reads `Deps.HubSlots`, calls `hubCapHolds` and shares `hubRead`.**
  - `resumeParkedRuns` doc and `doc.go:147`: updated, covered.
  - `Deps.HubSlots` doc (`loop.go:166-167`), the `hubCapHeld` and `hubRead` field docs (`loop.go:385-388`), and the `hubCapHolds` doc and log wording (`starts.go:360-372`) all still describe the start step alone. **Not covered** (F1, F2).
  - `doc.go:99` "A dobby reads the hub once per tick" is **not covered** (F3).
  - `starts_test.go:124` `ATickWithNoReadyTaskNeverReadsTheHub` has no runs, so it still holds. Covered.
- **`clearParkMarkAfterGoto` gives an undecodable record its own way forward.**
  - The `TestParkedGoto_OverRealHub` row and its doc: updated, covered.
  - No other test or spec asserts the old "run the same goto again" text for this case. Covered.
  - The way forward names `lym fabric commit`. It is a real verb that stages the durable `_lym` directory, which holds `PlanAheadRecordRel` (`weft_verbs.go:186-200`). It is not in the closed denied list of `PATTERN-refusal-way-forward`. Covered.
- **`resumeVerdict` sets `Park` aside when a pause holds the run.**
  - Caller `hubRunIntents.Verdict` feeds `tenderengine.Resume` (`resume.go:130-139`), which then clears the intent and lifts the entries without driving the run. The run is left parked. Covered.
  - `tendercli/cli.go` long help and `tendercli/doc.go`: updated, covered.
  - No `contracts/orchrole` or skill text says a paused parked run is refused (grep found none). Covered.
  - `battencli/startguard_integration_test.go:238` uses its own aside, not `resumeAside`, so it is unaffected.
- **Commit trailers and PATTERN declarations.**
  - Each fixing commit (`a69d410`, `ab51883`, `304e61a`) carries a `Root-Cause:` naming the code the diff changes.
  - No `Pattern-Departure:` trailer, and the directive declares no PATTERN changes. Covered.

**Findings**

- **F1.** LOW · consistency · `internal/dobbyengine/loop.go:166-167` and `loop.go:385-388`
  - The `Deps.HubSlots` doc says it "is read only when a start is about to go ahead". The `hubCapHeld` and `hubRead` docs say they belong to "the start step".
  - `resumeParkedRuns` now reads `HubSlots` and shares both, so all three docs are stale.
  - Evidence: `loop.go:166-168`, `loop.go:385-388`, `parked.go:152-164`.
- **F2.** LOW · consistency · `internal/dobbyengine/starts.go:360-372`
  - `hubCapHolds` is documented as holding "a start", and its log lines read "hold starts: …" and "starts resume: …".
  - A held parked-run resume now logs "hold starts". Because `hubCapHeld` is shared, a resume hold followed by a start let through logs "starts resume" for an episode no start began.
  - Evidence: `starts.go:360-372`, `parked.go:162`.
- **F3.** LOW · consistency · `internal/dobbyengine/doc.go:99`
  - "A dobby reads the hub once per tick" no longer holds. The resume step reads `Deps.HubSlots` into its own `hub`, and the start step reads it again into a separate `hub`, so a tick can read the hub twice.
  - Evidence: `doc.go:99`, `parked.go:129,153-160`, `starts.go:159,195-203`.

**Tool calls**

1. Grepped `hub_max_runs`/`HubSlots` across docs, specs and Go files, because I needed the docs and readers of the hub cap beyond the diff.
2. Read the hub-cap passages of `dobbyengine/doc.go` and `loop.go`, the `hubRead` field, and the list of specs, because the seam and field docs were outside the diff.
3. Read `doc.go:88-100`, the `beamcli` status help and the `orchrole` mentions of `tender resume`, to check prose that describes the changed behaviour.
4. Grepped tests for the old goto and parked-refusal texts and for hub-read counts, to find assertions the diff could leave wrong.
5. Grepped `orchrole` and skills for "parked" and read `lym fabric commit`'s help, to check the new way forward names a working verb.

I created no throwaway repositories.
