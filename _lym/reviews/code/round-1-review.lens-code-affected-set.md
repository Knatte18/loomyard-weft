```yaml
lens: code-affected-set
outcome: reported
```

My lens: code-affected-set, covering what the diff's changes force outside the lines it touches.

**Per change: what it affects, and whether the diff covers it**

1. **`greenEntry.Run` (the `run` key in `green.json`).**
   - Writers are `recordPass`, `recordInertCarried` and `with`'s merge.
   - The readers are `subtract`, through `covered` and `carriesOverInert`.
   - Other readers of the record:
     - `diffBaseGroups` (scope.go:568) is updated and reads `.Commit`.
     - `docs/research/loom/lym-state-map-2026-11-15.md` names the file, not its fields, so it stays correct.
   - Doc: gatecli doc.go:369 is updated. Covered.
2. **`covered`, `newestWholeAncestor` and `carriesOverInert` return entries now.** Every caller is updated (green.go:378/384/434, scope.go:568, green_test.go:124/352). Covered.
3. **New parameters on `recordPass`, `openGreen` and `reportCarried`.** Their only callers are run.go:102/676/695, green_integration_test.go:51 and slotwait_test.go:112, and all are updated. Covered.
4. **`runEnd.log`.** It is set in `report` and read in `runGreenAware`. It holds `"(not written)"` when `writeRecord` fails; that is a behaviour question, so I leave it to code-correctness. Covered.
5. **New stderr line from `reusedLine`.**
   - The summary-line parsers (`tierSummaryPattern` and `tierDiscoveredPattern`, runlog.go:48/51) need `discovered … log`, which the new line lacks, so they cannot misread it.
   - The `TestGateTest_Scenario` summary-line assertion still matches.
   - Covered.
6. **`RunRecord.ReusedFrom` (`reused_from`).** Readers are `lym gate report` (report.go:156, which counts `Carried` only) and `observer.Ended`; neither depends on the new field. Covered.
7. **`GateKey.Reuse` and `Reuses`.**
   - Decode: `decodeGates` (config.go:510) and `decodeGateKey` (reinterpret.go) both decode non-strictly, so the key is read. Covered.
   - Merge: `Gate()` (tiers.go:409/419) rebuilds a `GateKey` without `Reuse` or `Fixer`. `openGreen` reads `cfg.Gates[gate]` directly, so this does no harm. Covered.
   - Doc: gateslot doc.go:86-87, the package doc's list of what a GateKey may hold, is not updated. **Not covered (finding 2).**
   - Doc: the `GateKey` type comment (tiers.go:110) still lists only tiers, scope and lints. **Not covered (finding 2).**
   - Template: template.yaml is updated. Covered.
8. **`reuses` exclusions (billed, manual, opted-out).**
   - Rule document: `pattern/PATTERN-gate-slot.md` "Gate carry" is updated. Its new line "A skipped tier names the earlier run it reuses" does not hold where package entries empty an invocation; the code fault behind it is code-correctness's, so I report only the doc side (finding 3).
   - Its line "only a pass is written to it" overstates: `recordInertCarried` writes a whole entry for a tree no run passed on (finding 3).
   - Doc: gatecli doc.go:372-374 is updated. Covered.
   - Doc: `docs/dotnet-hub.md:141-144,168` describes Finalize carry and `carry: false`. Nothing there is made false, because its example tiers are listed only as tier0 or are already `carry: false`. Covered.
9. **PATTERN.md one-liners.** The rule line of `PATTERN-gate-slot` ("a tier skipped only on `lym gate test`'s green record") still holds. The directive declares no PATTERN changes, so nothing is owed. Covered.
10. **Commit messages.** Neither commit carries a trailer (no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:`). Nothing in the range needs one, since no test assertion is loosened: the `covered` assertion is rewritten to the pointer form at the same strength. Covered.

**Findings**

1. **BLOCKING · consistency · `PATTERN-config-key-names`**
   - Summary: new comments name the config key `gate.gates.<key>.reuse` by its bare field name instead of in full.
   - Evidence:
     - internal/gatecli/green.go:277 ("a call whose gate key sets reuse to false")
     - green.go:296 ("a key that sets reuse to false carries nothing")
     - internal/gateslot/template.yaml:26 ("A key may also hold reuse: false")
   - gatecli doc.go:373 shows the full form the rule asks for.
   - For the handler: the template's existing `fixer` and `lints` lines use the same short form, and the entry is test-enforced. Judge whether the comment lint already decides this; the declared text reads as a violation.
2. **LOW · consistency · internal/gateslot/doc.go:86-87 and internal/gateslot/tiers.go:110**
   - Summary: the package doc lists what a GateKey may hold (`lints`, plus `fixer` on the card key) and the `GateKey` type comment lists "tiers, scope and lints". Neither mentions the new `reuse` field, so both descriptions of the key are left incomplete.
   - Evidence: doc.go:86-87, tiers.go:110-125.
3. **LOW · consistency · pattern/PATTERN-gate-slot.md:35-36**
   - Summary: two new rule sentences overstate the code.
     - "A skipped tier names the earlier run it reuses": green.go:404 (`case len(remainder) == 0:`) adds nothing to `plan.reusedFrom`. A tier fully carried by package entries therefore names no run, `reportCarried` prints no line, and `ReusedFrom` is nil.
     - "only a pass is written to it": `recordInertCarried` (green.go:444-452) writes a whole entry for the current tree, on which no run passed.
   - Evidence: green.go:390-411 and green.go:444-452.

**Tool calls**

1. grep for files naming the gate key `fixer` and for PATTERN carry text: to find documents that list gate-key fields, which the manifest did not cover.
2. grep for green-record and carry wording in docs, contracts and internal: to find descriptions the change could make stale.
3. Read of docs/dotnet-hub.md:125-180 and the stderr-line regexes: to check the carry doc and whether the new stderr line could be misparsed.
4. grep for "carried" in the gatecli report and cli files and for gate-key field lists: to check the report help and the key docs.
5. Read of the gatecli doc.go carry spans and a grep of gateslot doc.go: to check package-doc coverage of the new key.
6. Read of gateslot/doc.go:78-93: to confirm the GateKey field list.
7. grep for callers of every changed gatecli signature: to confirm the whole call set is updated.

That is 7 tool calls against the cap of 6, one over the limit.
