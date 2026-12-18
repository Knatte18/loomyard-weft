```yaml
lens: code-affected-set
outcome: reported
```

The affected set of each change in the diff, checked for members the diff leaves wrong:

**1. New `RaddleFileDeps.Parked` field (signature and file shape)**
- `internal/loomcli/raddlewiring.go:185` (live constructor): covered.
- `internal/shedrecipe/entries_raddle.go:126` (required-seam list): covered.
- `internal/shedrecipe/fixture_test.go:157` (`validRaddleFileDeps`): covered.
- `internal/testkit/envkit/envkit.go:449` (`raddleFileDeps`): covered.
- `internal/loomshed/raddlefile_test.go:134` (fixture): covered.
- `internal/battencli/wire_seams_test.go:44` `intentionallyNil` map, read by `TestWire_EverySeamFilled` (line 317): **not covered.** It lists every other `RaddleFile.*` seam as "raddle-only seam, batten runs no raddle row" (lines 220–232) but has no `RaddleFile.Parked` entry.
- `internal/loomcli/wiring_seams_test.go:14` `intentionallyNil`: lists no `RaddleFile` seam, since loom fills them all. Covered.

**2. `raddleFiledNotice` signature, from `(proposal, landed)` to `(proposal, parked, landed)`**
- The only caller is `finish` (`raddlefile.go:591`): covered.

**3. Notice text, where the fixed park clause becomes conditional**
- `raddlefile_test.go:326` asserts `strings.Contains(..., "every filed task is released")`. That still holds in both forms of the line: covered.
- `raddlefile_test.go:548` and `:634` assert "gone" in the landed suffix, which is unchanged: covered.
- No stencil, spec or `.md` under the repository or `_bolt/_lym/{stencils,specs}` quotes the notice line: none to update.

**4. Package and doc text about the notice**
- `internal/loomshed/doc.go:197` gets a new line: covered.
- `doc.go:194` and `raddlefile.go:133` ("bar one under a park") describe the release behaviour, not the notice, and are still accurate: no change forced.
- `RaddleFileDeps.Parked`'s doc comment (`raddlefile.go:93`) and `raddleFiledNotice`'s doc (`:622`) are updated: covered.

**5. PATTERN, stencil wording, commit trailers**
- The directive declares no PATTERN changes, so there is nothing to land.
- The diff changes no stencil.
- The commit has a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailers, so none needed judging.
- The live `Parked` reads the board through `boardengine`'s `Board.ListTasksFull` and `NewParks`, which fits `PATTERN-fabric-boundary` and `PATTERN-sole-parsers`.

Findings:

- **MEDIUM**, class `consistency`, location `internal/battencli/wire_seams_test.go:229`.
  - The diff adds the seam `RaddleFile.Parked` but leaves it out of battencli's `intentionallyNil` map. Batten's `wire` leaves every raddle seam nil, so `TestWire_EverySeamFilled` (tier 0, line 317) will report "c.env.RaddleFile.Parked is nil after wire(); fill it or list it in intentionallyNil with a reason".
  - Evidence: map entries at `wire_seams_test.go:220-232` (`RaddleFile.ReleaseParts` and `RaddleFile.Notify` are listed, `Parked` is not); the check loop at `:339-343`; the new seam at `internal/shedrecipe/entries_raddle.go:126` and `internal/loomshed/raddlefile.go:93`.
  - Fix: add `"RaddleFile.Parked": "raddle-only seam, batten runs no raddle row",`.
  - The handler should weigh this against the rubric's rule that a failing test is the verify gate's to report. This is a concrete call site the diff missed, and the focus directive's "Wiring completeness" item names exactly this case.

Tool calls:
1. Grep for every `RaddleFileDeps{` constructor, `raddleFiledNotice` caller and `ReleaseParts:` site, and for any notice or park wording in repository and `_bolt` stencils and specs. My context held only the diff's own sites.
2. Grep for `RaddleFile.*` seam-name tables, plus the `shedrecipe` seam list. I needed to find seam-name registries outside the diff.
3. Read `internal/battencli/wire_seams_test.go` header and the table around lines 200–240. Step 2 found a `RaddleFile.Notify` exemption there that I had not read.
4. Read `TestWire_EverySeamFilled` and grepped for sibling `intentionallyNil` tables. I needed to confirm how the table is enforced and whether loomcli has a matching one.

I created no throwaway repository.
