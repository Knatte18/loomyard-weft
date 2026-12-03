```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fixes for F1, F4 and F5.

**Findings**

1. **LOW** — `internal/dobbyengine/severe.go` `chaseStall`, the new `if err == nil { d.recordEvent(hubevents.KindChase, …) }`. No test fails if this change is reverted.
   - **Evidence:** `internal/dobbyengine/events_test.go` `TestRecordEvents_DobbyActs` has no row with `s.orchFails = []error{ErrNoOrchStrand}`. The `WithNoOrchStrandTheStallIsStillPostedUnderFull` row in `severe_test.go` asserts only the orch and Slack lines. The old code, which records inside the `err == nil || …ErrNoOrchStrand` branch, therefore still passes.
   - **Rubric basis:** this case was broken before the fix, and a break writes a false chase line into the pushed event record.
   - **Counter-consideration:** the fixer's rule adds a test only for a coverage-gap finding.

**Checked with no defect**

- **`chaseStall`:**
  - With `err == nil`, at either autonomy level, `ChasedAt` is set and one chase event is recorded.
  - With `ErrNoOrchStrand` under full, `ChasedAt` is set and no event is recorded.
  - With `ErrNoOrchStrand` under true, or any other error, neither happens.
  - State transitions are the same as before the fix.
- **`openingSlug`:**
  - `[operator] held fix-login: …` gives `fix-login`.
  - A keyed `severe halt fix-login Build/3:` gives `fix-login`.
  - A lone `:` as the slug word gives `""`.
  - A kind phrase with no following word gives `""`.
  - Its only non-test caller is `recordSlackPost`.
- **`TestOpeningSlug`:** the `Held`, `MergeReady`, `SplitReady` and `SevereHaltUnkeyed` rows were seen failing against the old code.
- **`hubevents/doc.go` and `dobbyengine/doc.go`:** the changed sentences match the code.

Tool calls:
- One grep for `openingSlug`, `KindSlackPost` and `severeHaltPrefix`: my context did not show all callers or the severe line formats.

I created no throwaway repositories.
