```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced every hunk of the diff to the goal points in the record's `## Goal`. The record has no `Added after Discussion` entries.

**Per change: the decision it traces to**

1. `internal/langtable` plan group: `Plan`, `TestFiles`, `PlanKind`, `FormatterKind`, `parsePlan`, `checkGlyphAlphabets`, `PlanRow`, `PlanLanguages`, `RowOfSourceExtension`, `IsAnyTestFile`, `FixtureDirsOf`, `AbsentPlanLanguage`, the `languages.yaml` plan groups and the doc.go text. Traces to D1, D2 and D3.
2. planparser row resolution: parse.go `parsePlanIn`, plan.go `languages`, glyphref.go `Languages`/`Row`/`kind`/`planLanguage`, join.go `sameLanguage`, validate.go `checkLanguageRecognized`. Traces to D1.
3. The planparser plankind.go registry, with `GoToolchain` and `ResignsMembers` reading it. Traces to D3.
4. resign.go `RebindResigns` and batcher boundary.go `csharpResignTargets`, both gated on `ResignsMembers`. Traces to D3 and D5 (resign targets).
5. Both halves of plan-language-mismatch: validate.go `checkLanguageMismatch` and planglyph languagemismatch.go. Traces to D5 (plan checks read the row).
6. reviewclass.go `isSourceTarget` and `Plan.IsTestFile`, replacing the `sourceExtensions`/`testFileMatchers` maps. Traces to D5.
7. loomcli landingdeps.go `fixerTestFileMatcher` and `Table.IsAnyTestFile`. Traces to D5 (fixer cap). It forces the edits to landingshed fixcap_test.go and loomcli finalize_queue_integration_test.go.
8. loomshed citations.go `isMemberGlyph`/`goPackageDirs`, plus gates.go and seamtest.go passing `langtable.Shipped()`. Traces to D5 (citations). It forces the seam_enforcement_test.go allowlist entry.
9. loomshed docgo.go `codeDir`. Traces to D5 (doc-go-unlisted).
10. loomcli fmtverb.go: the `formatters` registry and the `planFormat` refusals, plus doc.go, fmtverb_test.go and the registry test. Traces to D3 (formatter kind), D5 (`lym loom fmt` reads a row) and the D3 refusal wording.
11. validate.go `checkHandleMalformed` reads the row's source extensions instead of a `.go` literal. Forced by D6.
12. langtable literalscan_enforcement_test.go. Traces to D6.
13. The `PATTERN.md` entry and the `pattern/PATTERN-language-table.md` "plan names its row", registry and Literals text. These are rule documents that D1, D3 and D6 make stale, so they are forced.
14. loom-plan-spec.md, loom-plan-csharp-spec.md, loom-block-plan-overview.md, docs/languages.md and the unrecognized-language message. Trace to Plan texts.
15. loom-plan-checks-spec.md (the unrecognized and mismatch wording), plus the planparser, planglyph and loomcli doc.go edits. Forced by D1 and D5.
16. The cmd/lym filelength_test.go ratchet entries. Forced by the shrunk files.
17. validate_test.go changes `python` to `cobol` as the unknown language. Forced by D1, since python now names a row.
18. Tests: planlanguage_test.go, plankind_test.go, export_test.go `ParsePlanIn`, and the langtable test rows; testfile_test.go is deleted and its cases move into those tests. These trace to the acceptance criteria, and the move is forced by removing `IsTestFile(language, …)`.

No change traces to nothing. No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.

**Per decision: the changes that build it**

- D1 (a plan names a row): changes 1, 2, 13 and 18. Built.
- D2 (plan group): change 1. Built; the python row carries no plan group.
- D3 (kinds and registries): changes 1, 3, 4 and 10. Partly built: the C# seeds are not behind the csharp plan kind (F1).
- D5 (sites): changes 4 to 9. Built. internal/runplan needs no edit: its only language read, `GlyphLanguage` at postbatch.go:397, already resolves through the row.
- D6 (literal scan): changes 11, 12 and 13. Built. The exempt entries the diff adds beyond D6's named list, the gatecli, farmlisten and farmwire files, hold kind code. For example, only.go:36 and :94 are gated on `cfg.GoExtras()`, which is the go gate extras kind. D6 names `internal/langtable` in the exempt set but the test does not list it, and the record's literal intent still holds: the package holds no scanned literal, and `RequireNoStale` would refuse the entry.
- D8 (quarry stays): change 18 adds `TestShippedGlyphAlphabets_AreOnesQuarryParses`. No quarry or go.mod change is in the diff. Built.
- Plan texts: changes 14 and 15. Built.
- Out of scope: no Python glyph facts, no quarry change and no board entry change appear. Respected.
- Acceptance criteria: covered by the tests in change 18, the literal scan and the loomcli fmt tests.

**Findings**

- **F1.** Severity MEDIUM, class `scope`.
  - Location: `internal/planparser/csharpseed.go:27` (`CardCSharpSeeds`).
  - Summary: D3 asks the csharp plan kind to cover "C#'s seeds and resign targets". The diff puts only the resign targets behind it (the `ResignsMembers` gate in resign.go:285 and boundary.go:56). `CardCSharpSeeds` stays ungated, and no registry field in plankind.go stands for the seeds.
  - The change description concedes this as the writer's own design decision ("CardCSharpSeeds keeps no plan-kind gate"). The record holds no `Added after Discussion` entry and the commits carry no trailer that licenses it.
  - Note for the handler: gating would change seed output for a `go` or `none` plan on a dotnet hub, which conflicts with the goal's "behaviour stays". It may therefore belong as `decision` for the parent rather than as fixer work.
  - Evidence: decision record D3; csharpseed.go:27-40; gatecli/scopekind.go:91; plankind.go:302-313 in diff 012 (fields `goToolchain` and `resignsMembers` only).

No throwaway repository was created.

Tool calls:
1. Listed the functions in gatecli/only.go and cardtiers.go and grepped the range's commit bodies for trailers, to judge whether the D6 exempt entries hold kind code and whether any trailer licenses a departure. My context lacked both.
2. Read the `withOnlyTests` and `markedScope` entry guards and the callers of only.go and cardtiers.go, to confirm the literal-holding code sits behind a kind. My context lacked those bodies and callers.
