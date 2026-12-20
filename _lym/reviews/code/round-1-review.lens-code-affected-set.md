```yaml
lens: code-affected-set
outcome: reported
```

My task: check what the diff forces outside the lines it touches (the code-affected-set lens).

**Set per change**

| Change | What was checked | Result |
|---|---|---|
| `concludeReview`/`concludeFix` moved to `concludeHalf` | Signatures, the resume callers in `review.go`/`fix.go`, the rewritten doc comments | Covered. Callers and result shapes are unchanged. |
| `gitQueryError` used by `Delta` and `EncloseAt` | Both callers, the message strings, `ErrQuarryUnavailable` wrapping, the `delta.go` file header | Covered. The messages are built the same way. |
| Removed test functions | A repo-wide search for base `Test*` names of the six packages that no function now declares | Covered. They are named only under `docs/research/` data files, which are dated measurements. |
| Deleted test files and top-level helpers or types (names over 7 characters) | Code, `pattern/`, `PATTERN.md`, `cmd/`, `contracts/`, inventories | No stale reference found. The remaining hits are same-named symbols or files in other packages. |
| Test-file paths cited by path, including `cmd/lym` allowlist keys | Every `internal/<pkg>/…_test.go` path of the six packages | Covered. All of them exist. |
| `export_test.go` exports | Each exported name has a user outside `export_test.go` (regex-level check) | Covered |
| Deleted `testdata` files | None deleted | Nothing to check |
| Inventory rows (`loom-landing.md`, `webster-shed.md`) | Each row's named fakes against the test files the row lists | Two rows left stale (findings 1 and 2) |
| `PATTERN.md` and backgrounds, stencils, `Pattern-Departure:` trailers | No declared PATTERN changes, stencil edits or departure trailers | Nothing to check |

Limits of the search: helpers with names of 7 characters or fewer, and struct fields or grouped declarations, were not searched.

**Findings**

1. **NIT, consistency.** `docs/research/no-fake-other-modules/loom-landing.md:61`: the row for `shedfake.Shuttle`, `SeatRunner`, `BurlerHalfRunner`, `newLoomShuttle`, `newLoomSeats`, `newLoomBurler` and `writeBouncerJudge` still lists `resume_test.go`. At the base that file used `SeatRunner`; at HEAD a grep of `internal/loomrecipe/resume_test.go` for `shedfake`, `newLoomShuttle`, `newLoomSeats`, `newLoomBurler` and `writeBouncerJudge` finds nothing. The cut moved or removed those uses, so D8 asks for the row to drop the file or name what replaced it.

2. **NIT, consistency.** `docs/research/no-fake-other-modules/loom-landing.md:15`: the row for `fakeDriverPaneProbe`, `reedDriverPaneProbe` closures and `StrandStatus` literals still lists `driverlaunch_test.go`. At HEAD `internal/loomcli/driverlaunch_test.go` has no match for `StrandStatus`, `Strands` or `reed.`, since `TestReedDriverPaneProbe_Strands_ReturnsStatusStrands` was removed. I did not confirm whether the file still uses any other fake the row names, so check that before dropping it from the row.

**Tool calls** (6)

1. Grep of the tree for removed names: the manifest held no reference search. It failed on a pathspec and returned only partial output.
2. The same search, corrected: needed because of that failure.
3. Cited test paths, inventory rows and `export_test.go` uses: none of these were in the manifest.
4. Inventory rows against where each fake now lives, plus stale `_test.go` and `Test*` mentions: the inventory files were not in the manifest.
5. Removed `Test*` names against the whole tree, plus rows 15 and 61 and the files they list: needed to confirm the hits from call 4.
6. Filtered the saved output of call 5: it was too large to display.

I created no throwaway repository.
