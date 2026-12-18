```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the Goal's points.

**Decisions.** The record has no `Added after Discussion` entries, and its `## Rulings` section is absent or empty. The Goal's `## Idea` is a single "or" with two branches:
- **G1:** `circling continue` honours a grant recorded for the escalated round and runs the one extra round it grants.
- **G2 (the alternative):** remove the verb that writes the grant, so no run is told an extra round exists when none can run.

**Changes and what each traces to.**
- **C1. Cap derived from the granted round** (`internal/shedadapters/capgrant.go`: `GrantedHardCap` replaces `GrantedRounds`, and the unexported `grantedHardCap` replaces `grantedRounds`). Traces to G1. It is the core fix that lets a grant recorded past the cap clear the cap.
- **C2. Every reader of the cap moved onto the new rule.** Traces to G1, as edits C1 forces:
  - the continue verb's cap check and refusal message, plus its `circlingDeps` field and wiring (`internal/loomcli/circling.go:98-99, 206-221, 539-541`);
  - `Bouncer.atHardCap` (`internal/shedadapters/bouncer.go:1358, 1371`);
  - `RecordInScopeContinue` (`internal/shedadapters/circling.go:123-128`), which needs only whether a grant exists now that `GrantedRounds` is gone.
- **C3. Prose updated to the new rule.** Forced by C1, since the old "raises by one" wording went stale:
  - `circling continue` help text (`internal/loomcli/circling.go:728`);
  - the loom arbiter stencil (`contracts/stencils/loom/loom-template-arbiter.md:132`);
  - the arbiter's extra-round reading (`internal/shedarbiter/rulings.go:49`);
  - `arbiterstop.BudgetRuling.MayContinue`'s doc (`internal/arbiterstop/budget.go:20-21`);
  - the package doc (`internal/shedadapters/doc.go:209-210`), the `capgrant.go` header, and `docs/overview.md:1835-1838`.
- **C4. Tests.** Forced by C1 and C2, as a regression for G1:
  - the fake's `grantedHardCap` stub (`internal/loomcli/circling_test.go:111`);
  - `TestRecordHardCapGrant` now asserts through `GrantedHardCap` (`internal/shedadapters/circling_test.go:232-238`);
  - a new regression row in `TestBouncer_Escalation_RecordedDecision`: a grant recorded past the cap, at round 2 under cap 1 (`internal/shedadapters/bouncer_escalation_test.go:273`).
- **C5. Commit 2ca38f05c** folds the two-line `atHardCap` doc comment into one line to stay inside bouncer.go's file-length ratchet. It is forced by C2's doc edit under `PATTERN-file-length` and is not new scope.

**Which changes build each Goal point.**
- **G1:** C1, C2, C3 and C4.
- **G2:** none, which is correct. The Goal's "or" lets the change take either branch, and the diff took G1. Removing the grant verb would contradict G1.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and the Goal point the diff chose is built. I checked whether the diff fully delivers G1 (for example, whether the continue verb's unclamped perch cap agrees with the Bouncer's amendment-clamped cap). That is correctness, owned by the other lenses and the handler, not scope.

Tool calls:
1. `git show --stat` and `git show 2ca38f05c`, because my context had the combined diff but not what the second commit alone changed, which I needed to trace C5.

No throwaway repository was created.
