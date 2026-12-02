```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. For each finding whose premise is a set, rerun its search and check the fix covers every member.

Findings left unchecked: F7, F8 and F9 (doc-list findings; my calls went to the BLOCKING set findings first). F1, F3, F4, F6 and F10 have no set premise, so they are outside this lens.

no findings

- **F2:** The set is every `NilSeams` caller and every builder of `landingshed.Deps`.
  - `NilSeams` callers: `loomcli/wiring_seams_test.go:233`, `wiring_darn_test.go:109`, `wiring_beam_test.go:78`, `battencli/wire_seams_test.go:332` and `envkit_test.go:68`. All of them skip `nilLegal` paths, so adding the three seams to `nilLegal` clears every one.
  - The only production builder of `landingshed.Deps` is `landingDeps` (`loomcli/landingdeps.go:120`, reached from `sharedbootstrap.go:482` and `landingdeps.go:482`). So card 7's "each set by `landingDeps`" covers every wiring site.
- **F5:** The set is every test that drops a live ask report. There are exactly two: `burlerengine/parentreview_test.go:669/684` and `shedadapters/parentseat_test.go:255/295`. Card 3 now names both as unchanged.

Tool calls beyond context:
1. Grepped `NilSeams(`/`nilLegal` across `internal` and `cmd`: my context lacked the full set of nil-seam checkers (F2).
2. Grepped for tests that remove `ReportPath` or set `dropReport`: my context lacked the full set of dropped-report rows (F5).
3. Read the `NilSeams` loops in the loomcli and battencli wiring tests and envkit's `collectSeamStructs`: needed to confirm they honour `nilLegal` (F2).
4. Grepped production builders of `landingshed.Deps`: my context lacked every site that wires the new seams (F2).

No throwaway repositories created.
