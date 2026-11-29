```yaml
lens: repo-invariants
outcome: reported
```

Task: repo-invariants lens. For each card I checked reflective seam tests over the structs it widens, the one-tier-per-file rule for its new tests, `doc.go`/`PATTERN.md`/`pattern/` text its Intent makes wrong, and card order.

**Per card, each invariant checked**

- Card 1:
  - Seams: held. It adds no struct field.
  - Tier: held. The new file is tier1.
  - Docs: held.
  - Order: held. It passes against today's code.
- Card 2:
  - Seams: held. No test reflects over the `StatusCodec` and `RunLocks` field sets (no `lym:seam` names them).
  - Tier: at risk. The tier0 `TestTakeoverEntry_DeclaresShedsTakeoverKeys` goes into card 1's package with no file named, and card 1's file is tier1.
  - Docs: broken. The status-codec paragraph in `internal/shedengine/doc.go` names only `StatusLastMachine` and `StatusRecorded`.
  - Order: held.
- Card 3:
  - Seams: held.
  - Tier: held. `takeover_test.go` is tier0.
  - Docs: held. It extends `internal/fabriccore/doc.go`.
  - Order: held. `TakeoverEntry` comes from card 2.
- Card 4:
  - Seams: held.
  - Tier: held. The moved tests are tier1.
  - Docs: `internal/fabricengine/doc.go` is held because the card edits it. `pattern/PATTERN-run-fsm.md` is broken.
  - Order: held. It uses card 1's helpers and card 2's fields.
- Card 5:
  - Seams: held.
  - Tier: held. Tier0, in the same `takeover_test.go`.
  - Docs: held.
  - Order: held.
- Card 6:
  - Seams, tier and order: held.
  - Docs: held. No doc names `handOverNotice`.
- Card 7: all four held. No doc names `integrateConflict`.
- Card 8: all four held. No doc names `skippedPath`.
- Card 9:
  - Seams: held. `TestMergeState_Record` keeps its `//lym:seam internal/fabricengine#MergeStateForTest` and is edited.
  - Tier: held. `merge_test.go` is tier0.
  - Docs: held. `mergeerrors.go`, the `resetMergeSides` comment and `MergeStateForTest` are in its targets.
  - Order: held.
- Card 10:
  - Seams: held. `Snapshot` and `Action` gain fields, but core and engine tests only DeepEqual them; no field-set reflection or `lym:seam` names them.
  - Tier: held. `mergeflow_test.go` is tier0. `TestMerge_Snapshot` is tier1, file not named; the pattern is the same as card 2's, but no tier0 file is at stake.
  - Docs: held for `internal/fabricengine/doc.go`, which it extends.
  - Order: held. It uses card 9's `MergeRecord`.
- Card 11:
  - Seams: held.
  - Tier: held. Its tier0 tests join `mergeflow_test.go`, which is tier0.
  - Docs: broken. `internal/fabricengine/doc.go:521` names `recordedMergeGoneReason`, which card 11 deletes, and the card lists `doc.go` under Extends only.
  - Order: held. It deletes `concludeMergeSides` after card 10 stops using it.

**Findings**

1. BLOCKING, decision.
   - Location: `pattern/PATTERN-run-fsm.md` (card 4).
   - Summary: the background says the takeover hand-over rule is "Held by `TestRejectedRecordsPush_ReadsTheTakeover` and `TestHandOverTips` in `internal/fabricengine`". Card 4 moves `TestRejectedRecordsPush_ReadsTheTakeover` to `internal/shedengine`, and no card lists the file. D7 asks that every PATTERN background naming a moved symbol move in the same change.
   - Evidence: `pattern/PATTERN-run-fsm.md:65`; `_lym/plan/04-takeover-shed-cut.md:4,45`.
   - Fix: card 4 edits `pattern/PATTERN-run-fsm.md` to name the test in `internal/shedengine`.
2. MEDIUM, consistency.
   - Location: `internal/fabricengine/doc.go` (card 11).
   - Summary: the doc says "`MergeContinue` also refuses a checkout that no longer carries the recorded merge (`recordedMergeGoneReason`)". Card 11 deletes that function, and its Extends on `doc.go` cannot rewrite the sentence.
   - Evidence: `internal/fabricengine/doc.go:521`; `_lym/plan/11-merge-lifecycle-rule.md:38,48`.
   - Fix: move `internal/fabricengine/doc.go` from Extends to Edit on card 11 and name the core's `JudgeRecordedMergeGone` instead.
3. LOW, consistency.
   - Location: `internal/shedengine/doc.go` (card 2).
   - Summary: the "status codec" paragraph says `StatusLastMachine` and `StatusRecorded` supply the codec fabric's seam takes. Card 2 adds a third codec member, the takeover decoder, filled through `ParseStatusTolerant`, and no card lists the file.
   - Evidence: `internal/shedengine/doc.go:104-108`; `_lym/plan/02-takeover-entry-seam.md:33,37`.
   - Fix: card 2 edits `internal/shedengine/doc.go` to name `ParseStatusTolerant`'s `Takeover` as the decoder's source.
4. LOW, design.
   - Location: card 2, the `TestTakeoverEntry_DeclaresShedsTakeoverKeys` target.
   - Summary: the tier0 test goes into "the `shedengine_test` package card 1 creates", but no file is named. Card 1's only file is tier1, and `PATTERN-test-speed` says "The functions of one test file name one tier".
   - Evidence: `pattern/PATTERN-test-speed.md:24`; `_lym/plan/02-takeover-entry-seam.md:44`; `_lym/plan/01-takeover-status-bytes-test.md:20`.
   - Fix: name a tier0 file of its own in card 2, separate from card 1's tier1 file.

**Tool calls**

1. Searched for `lym:seam` on the widened structs, plus core, shed, layout and cli `doc.go` mentions: the manifest held no seam-directive search for these types.
2. Read `internal/shedengine/doc.go:100-115`, the tier-per-file rule in `PATTERN-test-speed`, and the hubforge importers among the guard tests: the shed codec doc and the tier rule were not in context.
3. Searched `doc.go`, `PATTERN.md`, `pattern/` and the merge files for the deleted merge symbol names: needed to find doc text naming them beyond `doc.go:521`.
4. Listed the fabric test files that use `reflect` or `go/parser`: needed to find reflective tests over `Snapshot`, `Action` and the seam structs.
5. Read the `reflect`/`lym:seam` lines in `executor_test.go`, `snapshotread_integration_test.go`, `midmerge_integration_test.go` and `removal_test.go`: needed to confirm they only DeepEqual and do not reflect over field sets.
