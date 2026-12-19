```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the proposals the fixer carried out as written (F2, F4, F5, F6, F7, F8, F10, F11, F13).

Proposals checked: F2, F4, F5, F6, F7, F8, F10, F11, F13. F1 and F12 were fixed differently, so they are not my lens's subject.

**Findings**

1. MEDIUM. Changed text: D8's new raise sentence, "A package whose test count rises before its deletion card lands, as D9's order makes it, is raised by the first card that adds its flows, rig tests or cap test".
   Summary: the proposal names only flow, rig and cap cards, but the row cards come first and can push the test count up on their own.
   Evidence:
   - D9 puts "after the D2 and D3 rows and flows exist and before the deletion cards".
   - The Notes order is "`landingcore` with `landingshed`'s moves first; then the other packages".
   - D3 now makes new pure functions "with table rows" in `pairteardown` and `gitrepo`. It also sends the long new F7 list of fabricengine rules into `fabriccore` "with rows".
   - A new table-driven test for a new pure function is a new top-level test. `pattern/PATTERN-test-speed.md:416` counts "top-level test functions and subtest calls", and `:424` fails a tier run that passes the merge base's count.
   - Worked case: a `pairteardown` row card adds `TestTeardownChoices` before any flow card exists. That call fails the count check, and D8 names no raise for it.
   - The proposal should name "the first card that adds a top-level test of the package, rows included".

2. LOW. Changed text: D8, where the new sentence "no cost finding is expected in those cards" sits beside the unchanged rationale "the gate judges a tier1 run against the tier2 baseline, and new flows may raise a cost finding".
   Summary: the rationale now reads against the raise the proposal added. A raised package has no cost baselines, so its new flows cannot raise a cost finding.
   Evidence: both sentences are in D8. `pattern/PATTERN-test-speed.md:429` says "The rise also drops the package's cost baselines until the landing sets them again."

3. LOW. Changed text: D3's gitrepo bullet, "the inventory's row for those texts in `docs/research/no-fake-other-modules/fabric-batten.md` governs it".
   Summary: deferring to that row brings in its requirements without saying so, and the plan cards would inherit them unstated.
   Evidence: `fabric-batten.md:42` gives the stderr texts the verdict `external`, with "Recorded stderr with source lines; `transport_integration_test.go` is the start of the contract test". A new stderr-fed row for the push round's outcome mapping would therefore need recorded stderr with its source and a contract test. D3 and its criterion name neither.

**Checked and found sound**
- F4: `scankit` counts `gitkit` calls, and gitrepo's tests already import `gitkit`, so no import cycle.
- F6: the stderr line matches `cmd/testtiming/redundancy.go:274`.
- F13: consistent with D6 dropping the narrowed-gate flow.
- F2, F8 and F10 hold against the code.
- F7: `destroygate.go` reads per ownership kind. `PATTERN-fabric-core`'s phased snapshot, which Scope already defers to, covers that, so there is no breakage.

No throwaway repository was created.

Tool calls:
- I read `internal/fabricengine/destroygate.go:20-70` and the snapshot lines of `pattern/PATTERN-fabric-core.md`, to test whether F7's destroy-gate move breaks the read order. My context held neither.
