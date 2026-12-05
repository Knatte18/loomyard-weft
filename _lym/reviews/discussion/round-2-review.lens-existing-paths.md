```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the decision record's changes, round 2, which is incremental.

**Paths traced, per decision:**
- D1, `gate.scoper` validation, `internal/gateslot/config.go:463`: the refusal lists the names through `scoperNameList` in table order. Survives if the shipped file keeps the order go, none, dotnet, python.
- D1, plan language resolution: `planLanguage`, `internal/planparser/glyphref.go:55`, feeds `GoToolchain` and `GlyphLanguage`. Their readers are `validate.go`, `targetdirs.go`, `exportname.go`, `verifypackage.go`, `verifymodule.go`, `vocabname.go`, `planglyph/resign.go`, `loomshed/plancontext.go` and `loomshed/testtier.go`. Survives: a resolved `dotnet` reads as the csharp alphabet, and `go` or an absent language reads as GoToolchain, as D1 says.
- D2/D5, narrowing trust: `gateslot.Config.NarrowingTrusted` ← `loomcli/roundgate.go:39` ← `landingdeps.go:335` and `darnwiring.go:61` → `landingshed/finalize.go:1319`. Survives: only the go row sets a narrowing source, and every failure path still returns false.
- D2/D5, fixer cap test files: `fixerTestFileMatcher`, `loomcli/landingdeps.go:788`, reads `PlanLanguage` and `IsTestFile`, or `IsAnyLanguageTestFile`. Survives. A plan naming `dotnet` now gets the csharp patterns instead of "every path is a test". D5's stated exception covers this.
- D5, fixer cap build config: `FixCap.Exceeded`, `isBuildConfigPath`, `landingshed/fixcap.go`. Survives for the listed names. Handler territory: the `Directory.Build.` prefix and `.github` sit in neither D2 nor D5's fixed list.
- D5, shell guard: `sourceFilePattern`, `shellguard/rows.go:311`, is rendered at launch, and running sessions keep their old pattern, as they do today. Survives in its result. The import path breaks; see F-EP1.
- D5, merge overlap: `computeOverlap`, `landingshed/mergerecord.go:115`. Survives under the `go-packages` reading.
- D5, citations: `isMemberGlyph` and `goPackageDirs`, `loomshed/citations.go:196,254`. Survives.
- D5, doc-go: `codeDir`, `loomshed/docgo.go:131`. Survives for `.go`. `"doc.go"` and `"_test.go"` stay as longer literals, as D6's Bound allows.
- D5, fmt: `loomcli/fmtverb.go:62`. The result survives. The refusal text changes per D3, outside D5's listed packages.
- D3, build cache: `buildcache.Trim(ctx, scoper string, …)`, `buildcache/buildcache.go:84`. It is called from `beamcli/dobbyprime.go:41` and `cleanupcli/segments.go:153` with `cfg.Scoper` and looks the name up in a package-level table. Survives once its signature takes the row. That is call-site work, not flagged.
- D3/D7, farm language list: `farmwire.Languages()`, `farmwire/dependency.go:26`, is a fixed list of go and dotnet. Survives as long as D7's "rows owning a farm block" replaces it. Call-site work, not flagged.
- D3, consumers without a hub config: the shell guard's import set. Breaks: F-EP1.

**Findings:**

- **F-EP1 — BLOCKING, design, `_lym/discussion/decision-record.md#D3`, on the changed hunk "The farm server and the shell guard load no hub config, and read the embedded table through the one load of it in `internal/langtable` (new)."**
  - **Summary:** D3 has `internal/shellguard` read the embedded table through `internal/langtable`. PATTERN-leaf-packages closes shellguard's imports to the standard library, `internal/agentname` and `internal/gateslot`. The record declares no PATTERN-leaf-packages change and names no route through an already admitted import, so the shell guard path D5 re-seats breaks a listed constraint.
  - **Evidence:**
    - `pattern/PATTERN-leaf-packages.md:70-76` ("Imports only the standard library, `internal/agentname` and `internal/gateslot`").
    - `go list` imports of `internal/shellguard`: fmt, agentname, gateslot, maps, slices, strings.
    - `internal/shellguard/rows.go:311`.
  - **Fix:** In D3, name how the shell guard reaches the rows' guard extensions. Either declare a PATTERN-leaf-packages change under `## PATTERN changes` admitting `internal/langtable` to shellguard's set, with its reason, or have `internal/gateslot` expose the rows' shell guard extensions so shellguard adds no import.

Tool calls:
1. Grep for readers of `LookupScoper`, `ScoperRow()`, `PlanLanguage` and `GoToolchain`: needed to trace every reader of the scoper row and plan language, which the manifest lacked.
2. Read `reviewclass.go` 60–110, `glyphref.go` 85–125, `buildcache.go` 70–100 and the `buildcache` callers: needed for the plan-language helpers and `buildcache`'s package-level lookup path.
3. Read `planLanguage`, the `farmwire` Language constants, the `scoperNameList` callers and the template mentions: needed for the plan resolution mapping, the wire language values and `gate.scoper` validation.

I created no throwaway repositories.
