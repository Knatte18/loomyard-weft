```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the decision that asks for it, and checks each decision for a change that builds it.

**Per change:**
- **C1, the age bound.** It adds the `historyMaxAge` constant, gives `newRunHistory` a `since` parameter with a `record.Start.Before(since)` skip, and has `ChooseMachine` pass `p.Now.Add(-historyMaxAge)` (`internal/gateslot/chooser.go:30-33, 219, 306-313`).
  - It traces to G2 ("Fix the chooser at that cause") and to A1 ("fix each cause you can show").
- **C2, the new `TestChooseMachine` row `RunsStartedOverADayAgoCountAsNone`** (`internal/gateslot/chooser_test.go:117-127`).
  - It traces to G2 ("with a `ChooseMachine` row for it") and to A1 ("a ChooseMachine row that fails before the fix").
  - At the base, where nothing filters by age, the farm's figure is 458 s against 350 s here, so the row picks local and fails as A1 requires.
- **C3, the `runs` helper now sets `Start: ago(time.Hour)` and `ago` moves above it** (`chooser_test.go:27-37`).
  - This change is forced by C1: with zero Starts the bound would drop every record and break the existing rows.
- **C4, the comments.** These are the `ChooseMachine` doc line (`chooser.go:202`), the `newRunHistory` doc (`chooser.go:306-307`) and the package doc lines (`internal/gateslot/doc.go:80-81`).
  - All three are forced by C1, since the old text went stale under the bound.

**Per decision:**
- **G1, "Read the `placement` of the next whole Finalize tier2 records that stayed local".** A1 replaces it: it says to diagnose from code and from records written before 09:02 and not to wait for new records. No diff artifact is due, and the diagnosis sits in the commit message and `summary.md`. No finding.
- **G2, fix the chooser at the cause, with a row.** C1 and C2 build it.
- **A1, "Diagnose from code".**
  - Diagnose and fix each cause shown, with a row that fails before the fix: C1 and C2 build this.
  - "Do not change gate.tiers.tier2.farm": the diff touches no config, and the gate's config file is outside this repository. This holds.
  - The aim ("picks the farm unless the farm is down or busier than Neve"): C1 builds toward it. Whether the bound fully meets the aim is a correctness question for the other lenses and the handler.

**Findings:** none. Every change traces to G2 or A1, or is forced by C1, and every decision is built or replaced by A1. Nothing in the diff is unrequested scope.

Tool calls: none. I created no throwaway repositories.
