```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that pins it.

**Behaviour → pinning test**

- The gated Step 4 fragment tells the writer to run the reported failure's test itself and not ask its parent (`darn-fragment-make-change-gated.md:10-17`). This is static stencil prose, so it is exempt and needs no row. The diff still pins it, through `TestDarnSpec`'s gate-fixed row (`spec_test.go:160-168`, constants `gatedReportedFailureRun` and `gatedReportedFailureAsk`). See finding 1.
- The Step 3 wording "Run no `lym gate test` yourself beyond step 1's run." (`darn-fragment-make-change-gated.md:24-25`) is static prose, exempt. Its changed line serves as the marker that `DarnTable` chose the gated fragment. That marker is held by:
  - `TestDarnSpec`'s gated and ungated rows (`spec_test.go:137,165`);
  - `TestWire_DarnRecipe`'s "drops its gate runs only for a pair run whose gate_fixer holds a model-spec" rows (`wiring_darn_test.go:302-350`).
  Covered.
- The doc comments in `stencils.go:60-64` and `spec.go:73-95` add no behaviour, so no test applies.
- The diff changes no Go behaviour. `DarnTable`'s choice of fragment, its marker fills and the measuring call are unchanged, and existing rows cover them. No uncovered behaviour.

**Findings**

1. BLOCKING · consistency · `internal/darnengine/spec_test.go:86-91,163,165`
   The new constants `gatedReportedFailureRun` ("run that test once on your base yourself,") and `gatedReportedFailureAsk` ("asks the parent to run that test once on your base") assert the gated fragment's static prose. `pattern/PATTERN-test-speed.md:292-296` says "No test pins a stencil's static prose." A stencil test may pin only a marker set, a Fill round-trip, a Go-filled marker's position, a value Go fills, reads or names, a fragment Go chooses, or a rule across a stencil family. These two assertions are none of those. `gatedNoGateStep` already shows that Go chose the gated fragment.
   Evidence: `spec_test.go:86-91,163,165`; `pattern/PATTERN-test-speed.md:292-296`.
   Fix: drop both constants and their two assertions.
   Because the entry is labelled `bug`, the red-first gate then holds the handoff. The writer asks its parent to record `No test seam`, the one record still taken after Code-Review opens (prompt.md:33).

2. LOW · consistency · `internal/darnengine/spec_test.go:39,137`
   `gatedNoGateStep` changed from "3. Run no `lym gate test` yourself." to the longer "…yourself beyond step 1's run.". The first row's `wantNotInPrompt` check on the ungated prompt now forbids only the longer string, so it is looser than at the review base. The range's one `Loosened-Check:` trailer, on commit 50af1ab61, names only `TestWire_DarnRecipe`, not `TestDarnSpec`.
   Evidence: diff `003-internal-darnengine.diff:38-39`; `spec_test.go:137`; `git log` trailer of 50af1ab61.
   Fix: set the constant to the stable prefix "3. Run no `lym gate test` yourself", without the period, in both `spec_test.go` and `wiring_darn_test.go:306`. That prefix still matches the gated line, and the absence checks become no looser than at base. The fix needs no trailer.

Tool calls: none.
