```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff forces outside the lines it touches and checked whether the diff left any of it wrong.

**Per change: what it reaches, and whether it is covered**

1. **New `RaddleFiling.ReleaseParts` field and the `raddleFiled` result in `boardengine`.**
   - The only production caller is `loomshed/raddlefile.go:434` (`filing()`), which sets the field. Covered.
   - The `RaddleFiling{}` literals in `boardengine/raddlefile_test.go` at lines 302, 357, 386, 412, 562 and 598 leave the field false. Those tests file draft, which is what they assert. Covered.
   - The draft rule and release stamping in `boardCriticalSectionRollingBack` are updated, and so is its doc comment. Covered.
2. **New `Board.ReleaseRaddleParts`.**
   - Its one caller is the loomcli wiring. It has a test. Covered.
3. **New seam `RaddleFileDeps.ReleaseParts`.**
   - Production wiring in `loomcli/raddlewiring.go` and the loomshed fixture both fill it. Covered.
   - The shedrecipe entry's check that refuses a nil seam when the row is built (`internal/shedrecipe/entries_raddle.go:113-127`) lists `CreateBeam`, `Notify` and the other seams, but not `ReleaseParts`. **Not covered** (finding 1).
   - The no-op seam sets in `internal/testkit/envkit/envkit.go:430-454` (doc comment: "every seam is a no-op or an empty answer") and `internal/shedrecipe/fixture_test.go:140-161` leave it nil. Not covered; part of finding 1.
   - The seam table in `internal/battencli/wire_seams_test.go:220-231` lists every other `RaddleFile.*` seam, but not this one. I did not confirm whether that test walks the fields by reflection; if it does, a failure there is the gate's to report.
4. **Closing notice text in `raddleFiledNotice`.**
   - The only assertion on it is in `loomshed/raddlefile_test.go`, updated by the diff. A search for the old phrase found it nowhere else in Go or md files. Covered.
5. **`raddlePresentRules` text and the `raddleModeRules` doc comment.**
   - No other file holds the old "lands on the board as a draft" wording. Covered.
6. **Doc comments that said filed tasks wait as drafts** (`boardengine/doc.go`, the `raddlefile.go` header, `loomshed/doc.go`, `loomshed/raddlefile.go`'s `Call`).
   - All updated, and a search found no raddle-specific draft statement left under `internal/`, `contracts/`, `docs/`, `plugins/` or `cmd/`.
   - `contracts/specs/raddle-proposal-spec.md:110` (the phrase "a draft's included") concerns another Sketch's stored proposal, which the change does not touch.
   - `plugins/ly/skills/board/SKILL.md:56` and `docs/getting-started.md:58` describe the generic draft rule and are still true.
   - Covered.
7. **Glossary `draft` and `drafter` rows.** Updated. Covered.
8. **Stencil line in `raddle-template-agent.md:98` ("draft" became "open").** Read against the amended board entry: it drops the claim that raddle tasks wait as drafts and weakens no other rule. The command it names, `lym board raddle &lt;slug&gt;`, prints one Sketch's proposal, the same as before the diff. Covered.
9. **Steps-warning comment in `loomcli/raddlewiring.go:249-250`.** It now says the parent "is told to move the steps … before their runs start". In fact the filed tasks are released in the same board write, before the notice is sent. **Comment does not match behaviour** (finding 2).
10. **PATTERN and rule documents.** The directive declares no PATTERN changes. No `pattern/` background or `PATTERN.md` entry describes how raddle tasks are filed. Commit `63a02a54` carries no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, and none is needed. Covered.

**Findings**

1. **LOW · consistency** · `internal/shedrecipe/entries_raddle.go:113-127`
   - **Summary:** the new `RaddleFile.ReleaseParts` seam is not in the check that refuses a nil seam when the row is built, yet `finish` calls it for every beam-shape filing. A nil seam therefore panics at run time instead of being refused at construction.
   - **Related gaps:** the no-op seam sets at `internal/testkit/envkit/envkit.go:432-454` and `internal/shedrecipe/fixture_test.go:142-161` leave it nil. The seam table at `internal/battencli/wire_seams_test.go:220-231` lacks a `RaddleFile.ReleaseParts` row.
   - **Precedent:** `ClaimStatus` is missing from the same check list already, so the gap is not new to this diff.
   - **Evidence:** `entries_raddle.go:123-126`; `loomshed/raddlefile.go`, `finish`, which calls `p.deps.ReleaseParts` right after `CreateBeam`.
2. **LOW · consistency** · `internal/loomcli/raddlewiring.go:249-250`
   - **Summary:** the rewritten comment says the parent is told to move the steps a filed body names before their runs start. For every shape but beam, though, `FileRaddle` releases the tasks in the board write that comes before the notices, so the parent's dobby can start a run before the warning arrives. The comment promises an order the code does not give.
   - **Evidence:** `boardengine/raddlefile.go:155-157`, where `raddleFiled` is returned so the tasks are released in the save; `raddlewiring.go:245-258`, where the notices go out after `FileRaddle` returns.

Tool calls:
1. Searched for `RaddleFileDeps{` and `RaddleFiling{` constructors, `FileRaddle` callers and the old notice and stencil phrases. My context had only the diff's own sites.
2. Read `shedrecipe/fixture_test.go` and `testkit/envkit/envkit.go` (the other seam constructors) and searched `pattern/` for raddle release text. These were outside the manifest.
3. Searched for the nil-seam check and for callers of the envkit and fixture deps, to learn whether a missing seam is refused.
4. Searched for `RaddleFile.&lt;seam&gt;` validation sites. I had not read where seams are validated.
5. Read the seam list in `shedrecipe/entries_raddle.go` and the `RaddleFile` rows of `battencli/wire_seams_test.go`, to confirm the gap.

I created no throwaway repository.
