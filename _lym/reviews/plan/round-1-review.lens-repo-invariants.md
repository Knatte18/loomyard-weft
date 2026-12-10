```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. Per card, I checked test seams, doc text the card falsifies, and card order (whether the card passes its own gate from the state the cards before it leave).

**Per-card list**

- Card 1. Seams: held (`SessionUsage` and `Result` are not walked by any `//lym:seam` test). Doc text: held (`sessionusage.go`, `run.go` and `doc.go` are edited). Order: held.
- Card 2. Seams: held. Doc text: weak, NIT. The `rollout.go` file header says the file answers interruption and context size; card 2 adds a usage read there and edits only `doc.go`. Order: held.
- Card 3. Seams: held (`RunState` is not seam-marked). Doc text: held. Order: held.
- Card 4. Seams: n/a. Doc text: held (the PATTERN lines and background moves are listed; the projected size is 15542 bytes against the 15564 line). Order: held.
- Card 5. Seams: held. Doc text: held. Order: held.
- Card 6. Seams: **broken**. `landingshed.Deps` gains `RecordLandedSize`, nil being a documented default. `envkit.NilSeams` reports it unless `envkit.go`'s `nilLegal` lists it or `FullEnv` fills it. `envkit.go` is in no card's targets. Doc text: held. Order: broken, follows from the seam break.
- Card 7. Seams: n/a. Doc text: held. Order: held (`AssertImportAllowlistNoStale` passes, because `configengine` is used).
- Cards 8, 9, 10 and 11. All held. The spec name prefix `raddle-` derives the family directory `raddle/`, so card 21's `{{.specs_dir}}/raddle/raddle-proposal-spec.md` path matches card 10.
- Card 12. Seams: held. The new test files are tier0 and `testmain_test.go` is untagged. Doc and order: held.
- Card 13. Held. Its `doc.go` and draft-rule doc are edited.
- Card 14. Seams: held. Doc text: weak, LOW. The `slugrule.go` file header still says only that the file "applies the pair slug rule, through a seam"; card 14 targets member glyphs only. Order: held.
- Cards 15, 16, 17, 19, 20, 22, 24 and 26. Held within this lens.
- Card 18. Seams: **broken**. `RecordWriteDeps` gains `ReadStored`. `envkit.FullEnv` (envkit.go:486-490) fills `RecordWrite` field by field, so `TestFullEnv_FillsEverySeam` reports `RecordWrite.ReadStored` nil. `envkit.go` is not targeted. Order: broken.
- Card 21. Seams: n/a. PATTERN-parent-directive: **broken**. Card 21 maps the `raddle` role in `roleOpeningStencils`, but the stencil it specifies carries no `{{.parent_directive}}` or `{{.edit_directive}}` marker. `RaddleTable`'s value list fills neither. `TestStencils_OpeningStencilsRenderParentDirective` fails on it. Order: broken.
- Card 23. Seams: **broken**, in three places.
  - `shedrecipe.Env` gains `RaddleWrite RaddleWriteEnv`, which nests `loomshed.RaddleWriteDeps` and `loomshed.RaddleCheck`, and `RaddleFile loomshed.RaddleFileDeps`. Every test reaching `envkit.NilSeams` must then carry a `//lym:seam` line for each new struct. Those tests are: loomcli `TestWire_EverySeamFilled`, `TestWire_DarnRecipe`, `TestWire_SamplerRecipe` and `TestWire_BeamRecipe`; battencli `TestWire_EverySeamFilled`; and envkit `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths`, `TestNilSeams_SkipsNilLegalPaths`, `TestFullEnv_PathFieldsAbsoluteUnderOneRoot` and `TestSeamMarkers_ReflectiveTestsAreMarked`. Card 23 lists them under Uses only.
  - `envkit.FullEnv` must fill the new seams.
  - battencli's `intentionallyNil` must list the loom-only `RaddleWrite.*` and `RaddleFile.*` paths, as it lists `Pawl.*`.

  Order: broken.
- Card 25. Seams: **broken**. `pawlengine.Deps.HandOff` and `Paths.HandOffMarker` need two changes nothing targets:
  - envkit `FullEnv` fills Pawl explicitly (envkit.go:374-394). An unfilled `HandOff` fails `TestFullEnv_FillsEverySeam`, and an empty `HandOffMarker` fails `TestFullEnv_PathFieldsAbsoluteUnderOneRoot`.
  - battencli `TestWire_EverySeamFilled` needs a `Pawl.HandOff` entry in `intentionallyNil`, which lists the loom-only Pawl seams one by one (wire_seams_test.go:48-54).

  Order: broken.
- Card 27. Held.

**Findings**

1. BLOCKING, design. Location: `_lym/plan/23-raddle-recipe.md`, with the same method gap in cards 6, 18 and 25.
   - Summary: every card that adds a seam to `shedrecipe.Env` or to a nested deps struct leaves the shared seam fixtures untargeted, so the reflective seam tests fail at that card's own gate. The fixtures are `internal/testkit/envkit/envkit.go` (`FullEnv`, `nilLegal`), the `//lym:seam` marker blocks of the tests that reach `NilSeams`, and `internal/battencli/wire_seams_test.go` `intentionallyNil`. The cards list those tests under Uses only. The gaps by card:
     - Card 23: `//lym:seam` markers for `shedrecipe#RaddleWriteEnv`, `loomshed#RaddleWriteDeps`, `loomshed#RaddleCheck` and `loomshed#RaddleFileDeps` on the ten tests above; the `FullEnv` fill; the batten `intentionallyNil` entries.
     - Card 18: `FullEnv` `RecordWrite.ReadStored`.
     - Card 25: `FullEnv` `Pawl.HandOff` and `Paths.HandOffMarker`; batten `Pawl.HandOff`.
     - Card 6: `nilLegal` or `FullEnv` `Landing.RecordLandedSize`.
   - Evidence:
     - internal/loomcli/wiring_seams_test.go:146-158, wiring_darn_test.go:42-55 and 387-400 (per-struct markers).
     - internal/testkit/envkit/envkit.go:48-67 (`nilLegal`), 171, 298, 374-394 and 486-490 (`FullEnv` fills deps field by field).
     - internal/battencli/wire_seams_test.go:38-54 and 212-222 (`intentionallyNil` per path, failing both ways).
     - PATTERN-test-speed background: "a test reaching `envkit.NilSeams` whose markers miss a struct the `Env` set holds" is refused.
   - Fix: add `internal/testkit/envkit/envkit.go`, `internal/battencli/wire_seams_test.go` and the marked loomcli and envkit tests under `**Edit:**` on the cards that add the seams, and name the markers, fills and `intentionallyNil` rows each one adds.

2. BLOCKING, design. Location: `_lym/plan/21-raddle-write-producer.md`.
   - Summary: card 21 maps the `raddle` role in `roleOpeningStencils`, but its stencil spec carries neither `{{.parent_directive}}` nor `{{.edit_directive}}`, and `RaddleTable` fills neither value. `TestStencils_OpeningStencilsRenderParentDirective` fails, which breaks PATTERN-parent-directive (test).
   - Evidence: contracts/stencils/parentdirective_test.go:110-131 (both marker scans over `roleOpeningStencils`). Card 21's stencil bullets and its `RaddleTable` value list.
   - Fix: card 21's stencil carries both directive markers, and `RaddleTable` fills `parent_directive` and `edit_directive` the way `DiscussionTable`'s lead seat does.

3. LOW, consistency. Location: `_lym/plan/14-raddle-store-slug-rule.md`.
   - Summary: the `slugrule.go` file header still describes the rule as the pair slug rule through a seam alone, and card 14 widens it to the raddle store without targeting the header.
   - Evidence: internal/boardengine/slugrule.go:1. Card 14 targets `checkNewSlugs` and `newSlugError` glyphs only.
   - Fix: add `internal/boardengine/slugrule.go` (the file self glyph) to card 14's targets, or have its Intent name the header rewrite.

4. NIT, consistency. Location: `_lym/plan/02-codex-usage-reader.md`.
   - Summary: the `rollout.go` header lists what the file answers (interruption, context size), and card 2 adds session usage there without updating the header.
   - Evidence: internal/shuttleengine/codexengine/rollout.go:1-2.
   - Fix: have card 2's Intent name the file header line.

I created no throwaway repository.

**Tool calls**
1. grep of the `//lym:seam` markers on the wiring tests: my context lacked which tests mark which structs.
2. Listed every test marked over `shedrecipe#Env`, plus envkit's markers: needed the full set the new Env fields affect.
3. grep of envkit `FullEnv`, `nilLegal`, the stencils parent-directive test and the specs family note: my context lacked how `FullEnv` fills deps and the stencil marker rule.
4. grep of battencli's `TestWire_EverySeamFilled` and the `wire.go` Env build: needed how batten judges nil seams.
5. Read of battencli's `NilSeams` assertion and its Env construction: needed whether `intentionallyNil` must match exactly.
6. grep of battencli `intentionallyNil` entries and the `NilSeams` walk: confirmed that loom-only seams are listed per path.
