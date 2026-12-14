```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch.

**Per change, the set found, covered or not**

1. **`missingCapabilitySkip` gains `approval store` and `skipped inside a farm run`** (`counters.go:96`).
   - The doc comment above it (`counters.go:91-95`) is covered.
   - `farmdoc.go:249-250` is covered.
   - `docs/gate-farm.md:358-359` is covered.
   - Its one reader, `counters.go:469`, takes the new alternatives with no change needed.
   - `TestCounters` rows TestH and TestI are covered.
   - The real skip texts in `creelcli/smoke_broker_test.go:123` and `farmkit.go:38` match the new alternatives. Covered.
2. **The new importer vet run** (`tiers.go` planTierRuns, `scope.importers`, `importersOf`).
   - `notRunTiers` already leaves vet runs out, so it needs no change. Covered.
   - The `summaryLogPathOf` and `runRecordOf` helpers now skip `vet ` lines; both comments are updated. Covered.
   - `TestGateTest_ScopeFlows` expects the tier0 `./user` vet run. Covered.
   - `TestPlanTierRuns` has a row for the run's place in the plan. Covered.
   - Slot rules: PATTERN-test-speed:86 and PATTERN-gate-slot:15 cover it unchanged, because the vet run is a tier run holding one slot. Covered.
   - `docs/dotnet-hub.md:28` ("no vet step") is still true. Covered.
   - Package doc: the stepsdoc.go "Importers" section is covered.
3. **`--guards` beside explicit targets now widens** (`targetsReach`, `scanGuards` merging recordings).
   - `docs/overview.md:1257-1258` is covered.
   - The stepsdoc.go Importers section's second paragraph is covered.
   - The `computeScope` comment (`scope.go`) is covered.
   - The new stdout notice line before the refusal envelope breaks the whole-stdout parse in `TestGateTest_LiveFlowsOverOneHub`. The test is updated, and the `Loosened-Check:` trailer on commit 994ef642 names the test and a measured cause (the parse error text). Covered.
   - The `scanGuards` doc comment is covered.
4. **A card gate's unrun-test lines** (`unrunEditedTestLines` and the `run.go:290-296` call).
   - stepsdoc.go's "Edited tiers" section gains the paragraph. Covered.
   - The `cardtiers.go` file header is covered.
   - The tier-call way forward (`--tier N &lt;pkg&gt; -- -run ...`) passes `tmuxTierRefusal`, since `namesPackage` is true. The no-package fallback is printed only for a command without `{targets}`, which the refusal does not cover. Covered.
   - PATTERN-test-speed's tier table needs no change. Covered.
   - The PATTERN-language-table gating of the call site is **not covered**; see finding 1.
5. **Doc split, doc.go to stepsdoc.go.**
   - The moved text is byte-identical apart from the two added passages; I checked this against the base.
   - The two "as Held tests below says" back-references in doc.go are reworded to "the Held tests section". Covered.
   - PATTERN-code-conventions "doc.go documents only that package": stepsdoc.go documents the same package only, as farmdoc.go already does. Covered.
   - PATTERN-file-length: `scope.go` is 962 lines (base 998), `doc.go` 894 (base 996), the new files are under 1000, and none is on the ratchet. Covered.
6. **`cardDependents`, `cardChanges` and `parentMergeBase` move to `changereach.go`.**
   - The callers are in the same package, and the `fabricengine` import moves along. Covered.
7. **The new `recordingKits` literal paths.**
   - They are one named declaration (`guardscan.go:29`), which satisfies PATTERN-code-conventions "Named constants". `impactset/graph.go:13` declares the lymbin path the same way. Covered.
8. **Commit messages.**
   - The one `Loosened-Check:` trailer has a measured cause.
   - The `Root-Cause:` trailer on 92468e6 names the regex gap the diff removes.
   - No `Pattern-Departure:` trailer is present, and none is needed.
   - No declared PATTERN changes are listed for this round, so nothing is due.
   - The diff touches no stencil.

**Findings**

1. **LOW, consistency**, at `internal/gatecli/run.go:290-296`. The Go-only `unrunEditedTestLines` is called for every card scope with no scope-kind field gating it. It parses `_test.go` files and `tiergate.Require` calls. It stays off other scopers only because the Go derivation alone sets `sc.changesRead` (`scope.go:371`). By contrast, the card-scope Go extras beside it are gated through `scopeKindOf(cfg)`: `vetsCardTagTiers` at `tiers.go` planTierRuns, and `closingLines`. PATTERN-language-table's rule (`pattern/PATTERN-language-table.md:22`) says code a row cannot say as data sits behind a kind the row names. Today the path cannot be reached off the Go scoper, so I rate it LOW, not BLOCKING. The fix is to gate the call on a scope-kind flag, such as the existing `readsTierTests` or a new one.

No throwaway repositories were created.

Tool calls:
- Grepped docs/, pattern/, gateslot doc and stencils for the vet step, `--guards` and the capability-skip wording, to find rule documents outside the manifest that describe the changed behaviour.
- Grepped gatecli tests for `notRunSuffix`, `runRecordOf` and summaryTier users, to find assertions that read card-gate output and the changed log helper.
- Read the PATTERN-code-conventions background and grepped for the existing kit-path constants, to judge the new `recordingKits` literals.
- Read `withEditedTiers`'s guard and the PATTERN-language-table rule lines, to check how the card-scope Go extras are gated by kind.
- Grepped the call sites of the new functions, the `scopeKind` fields and the card-form derivation, to locate any kind gating of the new steps.
- Grepped `changesRead` assignments, to confirm only the Go card derivation sets it.
