```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that each decision's state meets.

**Paths traced, per decision**

- D2 burlerengine: `Review` (`review.go:156`) and `Resume` (`review.go:245`) both reach `concludeReview`. The function serves both, so this **survives**.
- D2 burlerengine: `Fix` (`fix.go:217`) and `Resume` (`fix.go:338`) both reach `concludeFix`. The fork-audit fact against the not-done path **breaks**; see finding 1.
- D2 burlerengine: review's `keepAssistReports` runs before the outcome check (`review.go:291-292`). Today's order holds only if the function names that read before the outcome branch. **Survives**, but the record leaves the order implicit.
- D2 loomcli, stencil-pin rule: the start bootstrap (`start.go:657`) and the step bootstrap (`arm.go:720`) both reach `seedErr == nil` → `writeStencilPins` (`sharedbootstrap.go:175-176`). Nothing moves, so this **survives**.
- D2 loomcli, stencil-pin reader: `warnChangedStencils` (`stencilpins.go:39`) reads the pins on resume. Its tier0 test `TestResumeVerb_NamesStencilsChangedSinceTheRunStarted` and helper `editInstalledStencil` sit in `stencilpins_test.go` (lines 22, 58). D4's "The `stencilpins` file and its test go" can be read as that file. **Breaks**; see finding 2.
- D4 stencilpins step in the pre-bootstrap flow: the flow's first seed is the helper `seedAndCommitStatus` (`smoke_prebootstrap_integration_test.go:212`). That helper calls `loomshed.Seed` directly, writes no pins, and leaves every later bootstrap at `ErrSeedExists`. The first bootstrap seed comes after `dropStatus` (lines 321, 335) and the start at line 343; only from there on do pins exist. **Survives** only if the step goes after line 343; see finding 4.
- D4/D5 resumerefusal fold: the bootstrap's heal of an untracked origin record (`resumerefusal_integration_test.go:68-99`, reached in production through `arm.go:720` and `start.go:657`). D2 gives it no verdict and D4 gives it no home. **Breaks**; see finding 3.
- D6: `runReport` filters records by `--slug` in `reportKeeps` (`gatecli/report.go:177-178`, applied at line 269) before it computes `latest` (lines 328-333). The record's statement that `--slug` does not filter `package_costs` misreads this path. **Breaks** as a stated fact; the match on `measured` and `host` still works. See finding 5.
- D6: a `--no-carry` call runs with `-count=1` (`gatecli/doc.go:684`). **Survives**.
- D8: the `cmd/lym/tiersleep_test.go:21` allowlist keys `internal/loomcli/validateprogress_test.go`, which exists. D8 makes the entry follow the file. **Survives**.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md#D2` (burlerengine bullet)
   - The function takes the fork-audit error as a fact, but today `auditFixRound` runs only for a done fixer under a fix fan.
   - That call also logs its warnings and sets `base.Forks` and `base.Warnings`.
   - Feeding its error in up front would run it on not-done fixers too, which changes their logging and result fields.
   - The list of reads the result names (`keepAssistReports`, `acceptReview`, `acceptedReview`) leaves the audit out.
   - Evidence: `internal/burlerengine/fix.go:365-381`, `internal/burlerengine/cluster.go:940-969`.
   - Fix: name the audit as a read the result marks as due, run only after the outcome is done and under a fix fan.

2. MEDIUM, consistency, `_lym/discussion/decision-record.md#D4` (loomcli tier1 bullet)
   - "The `stencilpins` file and its test go" fits three files.
   - The production file `stencilpins.go` contradicts D2's "changes no `loomcli` production code".
   - The tier0 file `stencilpins_test.go` holds the kept resume-warning test and the `editInstalledStencil` helper the new step needs.
   - Evidence: `internal/loomcli/stencilpins.go:22,39`, `internal/loomcli/stencilpins_test.go:22,58`.
   - Fix: name `internal/loomcli/stencilpins_integration_test.go` as the file that goes.

3. MEDIUM, design, `_lym/discussion/decision-record.md#D4` (loomcli tier1 bullet)
   - The resumerefusal flow's second case pins the bootstrap committing an origin record a crash left untracked. That guards run state: left untracked, the record fails `fabricengine.Clean`'s precondition for good.
   - The case enters through the unexported `c.wire` and `c.seedAndCommitBootstrap` over `newWiredPairFixture`, the providerless hub. No family flow uses that hub.
   - D2 gives this rule no verdict, and D4's rule to fold it into the family whose hub shape it shares gives it no home that meets D4's exported-surface criterion.
   - Evidence: `internal/loomcli/resumerefusal_integration_test.go:68-99`, `internal/loomcli/smoke_helpers_test.go:154-158`. No `*family*_test.go` file references `providerlessHubRegistration` or `newWiredPairFixture`.

4. LOW, design, `_lym/discussion/decision-record.md#D4` (stencilpins step)
   - "After a seed" leaves open which seed the step builds on. The flow's helper seed writes no pins, so a step placed there finds none.
   - The step must follow a bootstrap's first seed, such as the start after `dropStatus`.
   - Evidence: `internal/loomcli/smoke_prebootstrap_integration_test.go:212,321-343`, `internal/loomcli/smoke_helpers_test.go:280-288`, `internal/loomcli/sharedbootstrap.go:149-176`.

5. MEDIUM, design, `_lym/discussion/decision-record.md#D6`
   - The claim that "`package_costs` holds the newest cost of any run on the machine and `--slug` does not filter it" is false.
   - `runReport` drops every record `reportKeeps` rejects by slug before it fills `latest`.
   - Evidence: `internal/gatecli/report.go:177-178,269-270,328-333`.
   - Fix: state that `--slug` filters it, pinned at those lines. The match on `measured` and `host` stays.

**Tool calls**

1. Grep of the `concludeReview` and `concludeFix` callers, the seed and start order in `smoke_prebootstrap_integration_test.go`, and the `tiersleep_test.go` allowlist key with its file. My context lacked the callers of the two functions, the order of the flow's subtests, and whether the allowlisted file exists.

I created no throwaway repository.
