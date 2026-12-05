```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record holds the board entry alone and has no `Added after Discussion` entries.
- **G1, what to do:** have the card gate (or `lym gate card-verify`) also run the tier1 tests of the packages whose test files the card edits, or warn when the card edits integration tests and only tier0 ran.
- **G2, related symptom:** the card's long target list compacted the implementer's context, so such a card could be split or its target list made cheaper to read. The entry raises this as a "could", not under "What to do".

**Changes and what each traces to:**
- **C1. Edited-tier selection** traces to G1: `withEditedTiers` and `testFileTiers` in `internal/gatecli/cardtiers.go:89-192`, the `editedTiers` field at `scope.go:95-97`, the `computeScope` call at `scope.go:322` and its doc line at `scope.go:204`.
- **C2. Planning the edited runs** traces to G1: `planTierRuns` adds `sc.editedTiers` after the kept tiers, at `tiers.go:93,126,147,150`.
- **C3. The not-run line counts an edited run** is forced by C2. It is the `notRunTiers` doc at `tiers.go:600` and the `doc.go` paragraph at lines 372-377. An edited run is a non-vet tier run, so `notRunTiers` counts it with no code change.
- **C4. The "Edited tiers" section in `doc.go`** (diff lines 385-401) is forced by C1 and C2, since the package doc documents the verb's behaviour.
- **C5. The move of `tagTiers` and `tagAddsFile`** to `cardtiers.go`, with the `scope.go` ratchet entry dropped in `cmd/lym/filelength_test.go`, is forced by C1. `scope.go` was a ratchet file at 1029 lines that may only shrink, and C1 adds lines to it, so it had to shed others. Once it is at or under the cap, PATTERN-file-length requires the entry to go. `scope.go` is now 981 lines.
- **C6. Tests** are forced by C1 through C3: `TestWithEditedTiers`, the new `TestPlanTierRuns` row, and the updated expectations in `TestGateTest_CardScope`, `TestGateTest_GreenCarry` and `TestGateTest_VetFailureNamesTheVetRun`.

**Decisions and the changes that build them:**
- **G1** is built by C1 and C2, with C3, C4 and C6 following from them. The diff takes the "run" option, not "warn". C1 builds G1 in a narrowed and a widened form; see findings 1 and 2.
- **G2** is built by no change, and the summary says the target list is left alone. The entry raises it as a symptom that "could" be acted on, not as an ask, and it lies outside gate code. No finding.

**Findings**

1. **MEDIUM, class `scope`,** at `internal/gatecli/cardtiers.go:98-106`, in the `eligible` closure of `withEditedTiers`.
   - **Summary:** the diff runs every declared, non-manual, targetable tier above tier0 whose test files the card edits, while the entry asks for tier1 only (the integration tier).
   - **Evidence:** the `eligible` closure at `cardtiers.go:98-106` accepts any `number &gt; 0`, and the doc's "Edited tiers" section says "each tier whose test files the change edits". The entry (`decision-record.md:16`) asks for "the tier1 tests of the packages whose test files the card edits". `pattern/PATTERN-test-speed.md:14` gives tier2 a real tmux server, run "in the keys that list it and by hand", and does not mark it manual.
   - **Effect:** a card that edits a tier2 test file now starts a tmux-tier run at its own card gate. The entry did not ask for that cost.
   - **Fix:** restrict the selection to tier1, or defer to the parent to rule that the widening is in scope.

2. **LOW, class `scope`,** at `internal/gatecli/cardtiers.go:115-129` and `testFileTiers` (`cardtiers.go:170-192`).
   - **Summary:** the entry keys the run on the package ("the packages whose test files the card edits"), but the diff keys it on each edited file's own tier.
   - **Effect:** a card that edits a package's support test file, which holds no test function and no tier tag (so `impactset.FileTier` returns 0), adds no tier1 run. The same holds for a card that edits only the package's tier0 test files. The tier1 tests of that package still run only at the batch gate, so G1 is built only in part.
   - **Evidence:** `testFileTiers` falls back to `impactset.FileTier` (`internal/impactset/guards.go:225-249`), which returns 0 for a file with no `Require` call and no constraint. `PATTERN-test-speed.md:29` says support files name no tier. The doc's Bound line (`doc.go` diff line 400) admits the narrower reading.
   - **Fix:** run each eligible higher tier over the scope packages in which the change edits any `_test.go` file. `{test_targets}` already keeps a package with no tests of that tier from starting a binary.

Tool calls: none.
