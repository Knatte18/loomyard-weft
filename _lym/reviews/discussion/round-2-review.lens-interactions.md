```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked each pair of the record's decisions, then each acceptance criterion against the decisions it touches.

**Pairs checked**
1. D2 (no `loomcli` rule moves) × D4 (single-case flows fold into a family or go where D2 moved the rule): **broken**. `resumerefusal`, `brokerrun` and `smoke_prebootstrap` use hub templates that no family uses, and D2 moves nothing they could follow.
2. D2 (the first-seed pin rule stays in `loomcli`) × D4 (the `stencilpins` case becomes a step of the `smoke_prebootstrap` flow): **broken**. The flow seeds its status file through a test helper, so no bootstrap there sees a first seed or writes pins.
3. D2 (the notice stamp is `orchcli`'s) × D5 (delete a lower package's answer only where the package adds no rule of its own): **broken**. Which seam stamps the autonomy and which does not is decided in `loomcli`.
4. D2 (the resume refusal assertion goes) × D4 (`resumerefusal` folds; flows drive only exported surfaces) × D5: **broken**. The flow's origin-record healing case is in no decision and enters through the unexported `seedAndCommitBootstrap`.
5. D2 (the caller classifies the run error into booleans) × D5 (burler's branches over the run error stay tested as rows): **broken**. The `errors.Is` mapping stays in the caller, where no row reaches it.
6. D2 (the burler function takes the fork-audit error as a fact) × the D2 Bound and the `Review: D2` criterion (no change of behaviour, today's read order): **broken**. Today the audit runs only for a fix whose fixer is done, under a fan, and logs warnings.
7. D2 criterion (the table reaches every branch) × D5 Rationale (the test-economy rule): **broken**. Every branch is asked for, not only the cases the rule admits.
8. Parent's added entry (deletion by the redundancy report, which is the proof) × D5 (the report is evidence, never a verdict) × support log's Rejected alternatives: **broken**.
9. Parent's added entry (its `-tags integration,tmux` command) × D4 and D5 (tier1 folds and deletions): **broken**. The command judges only tier0 tests.
10. Parent's added entry (cards only for new flows and core rows, plus one deletion card per package) × D3 rigs, D8 text updates, the `builderCallCap` lowering and the rig-card-first note: **broken**. None of that work has a card under the entry.
11. Scope (no production change unless a rule moves) and D2 (no `loomcli` production change) × D4 ("The `stencilpins` file and its test go"): **broken**. The wording is ambiguous between the test file and the production file.
12. D4 (`builderCallCap` lowered after the last parent merge) × D4 (the stencilpins step adds a bootstrap): held. The step adds no builder call site.
13. D6 (figures from the last `--no-carry` call) × D4 git-call criterion: held.
14. D6 × Open risks (a landing of `git-reads-in-process` moves the git calls): held. D6 has the description name it.
15. D3 (rigs fold the fakes) × D5 (keep every export another package or a kit calls): held.
16. D5 (delete orphaned fixtures) × D8 (allowlist entries follow their file, such as `tiersleep_test.go`'s): held.
17. Scope Out (`internal/loomcore`) × D2 (nothing moves into it): held.
18. D2 ratchet rule × D2 `planglyph` and `burlerengine` moves × `PATTERN-file-length` constraint: held.

**Findings**

1. MEDIUM, design, `decision-record.md` D4 (`internal/loomcli`, `tier1` bullet): three single-case flows have no home that D4's fold rule defines.
   - `resumerefusal` and `brokerrun` use `newWiredPairFixture`, which copies `providerlessHubRegistration`. `smoke_prebootstrap` uses `badReedUpRegistration`. No family file uses either template.
   - D2 moves no `loomcli` rule, so "goes where D2 moved its rule" sends nowhere.
   - The `stencilpins` home, "the flow that holds the `smoke_prebootstrap` steps after the fold", is therefore undefined too.
   - Evidence: `internal/loomcli/smoke_helpers_test.go:154-160,365,384`; `brokerrun_integration_test.go:63`; `resumerefusal_integration_test.go:41`; the `*family*_test.go` files use only `pairHubRegistration`, `beamHubRegistration` and `backendPairHubRegistration`.
   - Fix: name each flow's home, as D4 does for `lintfamily`, for example keeping `TestLoomVerbsOverABadReedPair` as its own flow.

2. MEDIUM, design, D4 and D2 (`resumerefusal`): the flow's second case, "bootstrap commits an origin record left untracked", is in no D2 candidate list and no D4 home.
   - It guards run state: left untracked, the record would permanently fail `fabricengine.Clean`'s first Preflight precondition row.
   - It enters through `c.seedAndCommitBootstrap`, so folding it under D4's exported-surface criterion either breaks that criterion or loses the case.
   - Evidence: `internal/loomcli/resumerefusal_integration_test.go:26-36,66-99`.

3. MEDIUM, design, D5 (the autonomy-stamp deletion) against D2's notice-stamp verdict: D5 deletes a lower package's answer only where the package under test adds no rule of its own, but `loomcli` adds one.
   - Its halt seams post through `orchcli.NotifyParentHalt`, while the budget notice posts unstamped through `NotifyParent` with `loomcore.ParentNoticeLine`. That per-seam choice is `loomcli`'s own.
   - Deleting the autonomy assertion from `TestNoticeSeams_StampTheNoticesTheyPost` leaves that choice untested. `orchcli`'s `notifyhalt_integration_test.go` tests only the stamp itself.
   - Evidence: `internal/loomcli/drivewiring.go:207`, `prepush.go:207`, `wiring.go:960`; `notifystamp_integration_test.go:131-136,195-199`.

4. MEDIUM, design, D2 (`burlerengine` bullet) against the D2 Bound and the `Review: D2` criterion: a function that takes the fork-audit error as an input fact cannot keep today's order.
   - Today `auditFixRound` runs only after the fixer is done and only under a fix fan, and it logs each warning and sets `Forks` and `Warnings` on the result. A not-done fixer returns `base` without them.
   - Computing the audit before the function would log and set them for a fixer that is not done, which is a change of behaviour.
   - In the same way, `keepAssistReports` runs before the outcome check in `concludeReview`, so the result's single "read due next" cannot express "copy the assist reports, then return" separately from "copy them, then `acceptReview`".
   - Evidence: `internal/burlerengine/fix.go:369-381`, `review.go:296-300`, `cluster.go:940-969`.
   - Fix: D2 states that the function decides in stages, or returns the ordered list of reads due, with the audit and the assist copy run by the caller only where each falls today.

5. MEDIUM, design, D5 (the shuttle-classification deletion) against D2's caller-side `errors.Is` classification: the rows cannot hold the branches D5 says stay tested there.
   - The rows take booleans, so the run-error-to-boolean mapping stays in the caller, outside every row: a not-started error carrying a setup screen falls to the catch-all, and requirements-unmet counts only under a fix fan.
   - D4's single engine flow over `fakeShuttle` is not stated to reach any run error.
   - Evidence: `internal/burlerengine/review.go:278-287`, `fix.go:357-367`.

6. MEDIUM, decision, the `Added after Discussion` entry "Deletion goes by the redundancy report, one card per package", against D5, D4 and Notes for the plan writer. It conflicts with the record in three ways:
   - Its command's `-tags integration,tmux` names no tier tag. `tierSelection` ignores such tags and selects `0`, so the run judges tier0 tests only. The tier1 flows D4 folds, including `planglyph`'s eight, are skipped and never judged. Evidence: `cmd/testtiming/main.go:217-232`; `cmd/testtiming/redundancy.go:19`, where the default with no tags is `tier0,tier1,tier2`.
   - Its line that the after-cut report "is the proof" contradicts D5's "evidence, never a verdict", the support log's Rejected alternative "the coverage tool sees no assertions", and `PATTERN-test-speed`'s Test economy section: coverage blocks do not see assertions, and a candidate is evidence, not a verdict.
   - It gives cards only to new flows and core rows, plus one deletion card per package. D3's rigs, D8's text and allowlist updates, the `builderCallCap` lowering and the note "the rig card precedes its flow and fold cards" have no card.
   - Only the parent can settle these. The writer reconciles D5's evidence line and the Rejected alternative once it does.

7. LOW, consistency, D4 ("The `stencilpins` file and its test go") against Scope and D2 (no `loomcli` production change):
   - Read one way, it means the production file `internal/loomcli/stencilpins.go`, which holds `writeStencilPins`, `warnChangedStencils` and `stencilsChangedNotice`.
   - Read another way, "its test" means the tier0 `stencilpins_test.go`. That file holds `editInstalledStencil`, which the new step needs, and `TestResumeVerb_NamesStencilsChangedSinceTheRunStarted`.
   - Fix: name `stencilpins_integration_test.go`.
   - Evidence: `internal/loomcli/stencilpins.go:22,39,63`; `stencilpins_test.go:22,58,122`.

8. LOW, design, D4 (the `stencilpins` step) against D2's first-seed guard: the step's "after a seed" has no bootstrap-made seed to build on in the `smoke_prebootstrap` flow.
   - That flow seeds its status file through `seedAndCommitStatus`, which calls `loomshed.Seed` directly.
   - Every later bootstrap then gets `ErrSeedExists`, so `writeStencilPins` never runs and `ReadStencilPins` finds nothing.
   - Fix: the step drops the status file and enters through `lym loom step` once to make the first seed, before it edits a stencil.
   - Evidence: `internal/loomcli/smoke_helpers_test.go:280-289`; `sharedbootstrap.go:149-176`.

9. LOW, design, the D2 and burler acceptance criteria against D5's rationale and the test-economy rule: "the table reaches every branch" asks for a row per branch.
   - The rule admits a row of its own only for a case that broke before or guards something critical, and says any other branch is caught by a broad test or goes untested.
   - Evidence: `loom-fragment-test-economy.md`, the case and branch bullets.

Tool calls: none. Every check above came from context already read. No throwaway repository was created.
