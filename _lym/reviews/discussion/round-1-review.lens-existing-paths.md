```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced the paths that already read or write what D1–D10 change. Four decisions break on paths the record does not mention.

**Paths traced, per decision:**
- **D1**, `gate.scoper` validated at `internal/gateslot/config.go:462` through `LookupScoper`: survives, because the row names equal today's values.
- **D1**, raw plan language passed from `fixerTestFileMatcher` (`internal/loomcli/landingdeps.go:788-798`) to `planparser.IsTestFile`: survives only if this reader also resolves the row. D1 says "every reader compares the resolved row", and that covers it.
- **D1**, `JoinParts` writes `language:` from the first part's raw string (`internal/planparser/join.go:216`): survives.
- **D2**, test-file patterns "only the plan side reads": breaks. The landing's fixer cap reads them (see finding 3).
- **D3**, `buildcache.Trim(ctx, cfg.Scoper, …)` called from `cleanupcli/segments.go:153` and `beamcli/dobbyprime.go:41`, which pass the scoper string after a config load: survives, if the row comes from that load.
- **D3/D5**, the farm route's `farmLanguage` treats a config with no scoper as Go (`internal/gatecli/farmroute.go:136-145`): survives, if the hand-built-config fallback is kept. The record does not mention it.
- **D5**, the gate's narrowing trust, reached from landing Finalize through `gateNarrowingTrustedLookup` (`internal/loomcli/roundgate.go:39-45`, `internal/landingshed/finalize.go:1319`): survives as a hub-row read.
- **D5**, the union of build-config names and extensions feeding both the shell guard's `sourceFilePattern` and `fixcap`: breaks (finding 1).
- **D5**, the `.go` package overlap in `internal/landingshed/mergerecord.go:121-130`: breaks, because none of D5's three readings fits it (finding 2).
- **D5**, the citation check in `internal/loomshed/citations.go:197` and `:254`: breaks, because there is no plan front matter to read (finding 4).
- **D5**, the plan's language read through front matter by `planparser`'s `sourceExtensions` and `testFileMatchers`: survives.
- **D5/D7**, the shell guard pattern rendered into each engine's launch: survives, because it comes from the same embedded table in the same build.

## Findings

1. **BLOCKING · design · `_lym/discussion/decision-record.md` D5, the "union of every row" bullet (and D2 Files)**
   One union of build-config names and extensions cannot reproduce what the shell guard and the landing check today, so D5's promise that every result stays the same fails for the `go` and `dotnet` rows.
   - The shell guard matches the extensions `.mod` and `.sum` (`internal/shellguard/rows.go:311`).
   - `fixcap` matches the whole names `go.mod`, `go.sum` and `go.work` (`internal/landingshed/fixcap.go:23`). `go.work` appears in no shell-guard extension.
   - If the shell guard derives from the names, a redirect into `x.mod` stops being refused, or `.work` starts being refused. Either way the guard changes, which goes against D1's bound "widens no guard".
   - The dotnet project-file extensions include `.fsproj` and `.vbproj` (`internal/gatecli/dotnetscope.go:139`). If the `dotnet` row lists them as build-config extensions, both sites change. If it does not, the row's Files group does not hold all of the language's build-config files.
   - Fix: D2/D5 should say which row fields each union site reads, or keep site-specific entries fixed at the site, so today's results stay the same.

2. **MEDIUM · design · `_lym/discussion/decision-record.md` Scope (mergerecord) and D5**
   Scope describes the literals in `internal/landingshed/mergerecord.go` as "build-config names". They are actually a Go-package overlap test (`HasSuffix(p, ".go")` builds `overlap.Packages`, `mergerecord.go:121-130`), which runs in every hub today.
   - None of D5's three readings fits this site.
   - The union reading would count `.cs` and `.py` directories as packages.
   - The hub-row reading would drop the Go package overlap in a `dotnet` hub, which reports it today.
   - D6's scan will flag the `".go"` literal, so whoever implements this has to choose without a stated rule.

3. **MEDIUM · design · `_lym/discussion/decision-record.md` D2 rationale ("only the plan side reads them today")**
   This premise is false, because the landing's fixer cap reads test-file patterns.
   - `fixerTestFileMatcher` reads the plan's language through `planparser.IsTestFile` for recipes that write a plan.
   - For every other recipe it uses `planparser.IsAnyLanguageTestFile`, the union of every language (`internal/loomcli/landingdeps.go:788-798`).
   - `FixCap.Exceeded` then uses these at Finalize and Parent-Align (`internal/landingshed/finalize.go:1450`, `internal/landingshed/parentalign.go:447`).
   - So the landing reads the union of the rows' test-file patterns, and D5 does not name that reading. When `python-plan-glyphs` sets python's patterns, the fixer cap changes in every hub. The record keeps python's patterns empty but does not state that effect.

4. **MEDIUM · design · `_lym/discussion/decision-record.md` D5, the "plan's row, through its front matter" bullet (citations)**
   `internal/loomshed/citations.go` checks a decision record's citations, and a decision record has no plan front matter or plan language.
   - It accepts both `.go` and `.cs` glyph units (`citations.go:197`), which is a union of the glyph rows.
   - It walks the tree for Go package directories (`citations.go:254`), using `.go` and the fixture directory `testdata`.
   - D5 has this site read the plan's row, which does not exist when the check runs. Reading the hub's row instead would change results in a `dotnet` hub, where `.go` units would stop being treated as glyphs.

Tool calls:
- shellguard's imports and its pattern background: to check whether the union can reach the guard package.
- mergerecord's `Packages` readers, the `IsTestFile` wiring and planparser's test-file maps: to see what reads test-file patterns.
- Other files that mention the scoper: to find readers outside the Scope sites.
- `loomshed/redfirstgate.go`, `fixerTestFileMatcher` and `reviewclass.go`'s matchers: to see how the landing reads test files.
- `citations.go`'s language reads: to see what language a decision-record check has.

I created no throwaway repositories.
