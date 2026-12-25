```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points, and every goal point to the changes that build it (lens code-scope).

**Decisions.** The answer key is a decision record alone, with no `Added after Discussion` entries.
- G1: the cost, timing and landed reports read the runs of a hub anchored below its repository root.
- G2: check every other reader of an archive tag's tree for the same mistake, and fix those that have it.
- G3: a test covers a hub anchored in a subdirectory for each of the three reports.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | New `internal/fabricengine/anchoredrecords.go` | G1, and used by G2 |
| 2 | `reportengine.Geometry.RecordsAnchor`, `Open` using the new reader, `PrimeGeometry` setting the anchor | G1 |
| 3 | `CodeReader` split out of `Reader` in `source.go` | Forced by 1: the anchored reader has no blame or pre-image reads |
| 4 | `landed --extract` through the anchored reader (`reportcli/landed.go`) | G1 |
| 5 | Fixer tally of `lym gate report` (`gatecli/report.go`) | G2 |
| 6 | `tools/tokencount` `main.go`, with comments in `shed.go` and `landed.go` | G2 |
| 7 | "tree-relative" reworded to "anchor-relative" in `reportengine`, `shedrun/paths.go` and `fabricengine/requiredseams.go` | Forced by 1 and 2: these comments stated the mistaken contract |
| 8 | `convergence_integration_test.go` on a `backend` anchor, with cost and landed checks added | G3 |
| 9 | `landed_integration_test.go` on a `backend` anchor | G3 |
| 10 | `replies_integration_test.go` on a `backend` anchor | Forced by 8 and 9: the package keeps one hub template, as commit 7cc2d39f5 says |
| 11 | `time_integration_test.go` in tokencount | Forced by 6 |
| 12 | Study preamble and index outcome in `docs/research` | Forced by G1 through `PATTERN-research-preamble` |

No change is unrequested scope.

**Decisions to changes**
- G1: built by 1, 2, 3, 4 and 7.
- G2: built by 5 and 6, but incomplete (finding 1).
- G3: built by 8 and 9. Cost, timing and landed each run on a subdirectory-anchored hub.

**Findings**

1. **MEDIUM, class `scope`, `tools/retro/retro.sh:30-32` (used at 103, 107 and 116).** The retro script reads an archive tag's tree with the same mistake, and the diff neither fixes nor mentions it.
   - **Evidence:** it sets `USAGE_DIR=_lym/usage`, `SHED_DIR=_lym/shed` and `REVIEWS_DIR=_lym/reviews`, commented as "The records' paths, inside an archive tag". It passes them unprefixed to `git ls-tree -r --name-only "$tag" -- "$USAGE_DIR"`, `git show "$tag:$SHED_DIR/$slug/status.json"` and `git ls-tree … -- "$REVIEWS_DIR"`.
   - **Effect:** for a tag anchored in `dotnet/`, all three reads come back empty. `usage.jsonl`, `rows.jsonl`, `facts.jsonl` and `keys.jsonl` get nothing, with no line in `missing.jsonl`, because the tag itself exists. The status read also discards its error with `2>/dev/null`.
   - **Reach:** the script takes any records repository through `RECORDS` (lines 26 and 49). By default it reads the hub of the repository that holds it, so a root-anchored hub is unaffected.
   - **Against the goal:** G2 says "Check every other reader of an archive tag's tree for the same mistake, and fix those that have it". `_lym/landing/summary.md` claims "The remaining readers already joined the anchor and are unchanged", which this script contradicts.
   - **Fix:** read `.lym-anchor` at the tag and prefix the three directories with it, using no prefix when it is absent, blank or `.`. Extend the existing `tools/retro/retro_integration_test.go` only if that fits as a case there.

**Checked, not a finding:** with `-weft`, tokencount reads a tag that records no anchor at its root. On the real `dotnet`-anchored hub, 18 of 19 archive tags record the marker. The one without it, `archive/haaland-friction/c322572eaaf3`, holds its records at the root under the older `_lyx` name, so no tag there is lost to that fallback.

**Tool calls**
1. Listed `tools/` and searched the tree for archive-tag readers outside the packages already read; the manifest covered no shell scripts or other tools.
2. Read `.lym-anchor` at every archive tag of subdirectory-anchored hubs on this machine; the context held no real tag's marker state.
3. Read `tools/retro/retro.sh` and searched `machinecost`, `codestats` and `tools/internal` for tag or records reads (none found); call 1 surfaced the script.
4. Listed the tree of the one tag with no marker; needed to judge the `-weft` fallback.

I created no throwaway repository.
