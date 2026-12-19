# Card 14 — planparser-rig

**Create:**
- `plan:internal/planparser_test#goodPlanVariant` -> `func goodPlanVariant(t *testing.T, files map[string]string) string`

**Delete:**
- `internal/planparser_test#richOverview`
- `internal/planparser_test#rewriteOverview`

**Edit:**
- `internal/planparser_test#TestSetApproved`
- `internal/planparser_test#TestOverlay`
- `internal/planparser_test#TestRewriteRefs_SubstitutesTargetsUsesAndPairs`
- `internal/planparser_test#TestRewriteRefs_TwoCardsSpellOneCanonicalStringDifferently`
- `internal/planparser_test#TestRewriteRefs_NothingToSubstituteLeavesFileUntouched`
- `internal/planparser_test#TestRewriteRefs_MissingPlanDirIsWrappedError`

**Uses:**
- `internal/planparser_test#goodPlanDir`
- `internal/planparser_test#writePlanFiles`
- `internal/planparser_test#minimalOverview`
- `internal/planparser/doc.go`

**Intent:** Give `internal/planparser`'s tests one plan builder over the golden fixture, and one overview writer (D3).
`testdata/goodplan` stays the fixture.

`goodPlanVariant`, in `parse_test.go` beside `goodPlanDir`, copies `testdata/goodplan` into a fresh `t.TempDir()` and applies `files` through `writePlanFiles`, so the package keeps one plan-file writer:
each key is a file name of the plan directory, `00-overview.md` or a card file, whose value replaces the file's content, and an empty value removes the file.
It returns the copy's directory, so a test parses and validates a plan that differs from the golden one by one card or field.
The overview variants go: `richOverview` and `rewriteOverview` are deleted.
`TestSetApproved` builds its plan with `goodPlanVariant`, whose golden overview holds a `root:` key, a framing paragraph and a `## Shared Decisions` section,
so its check that the flip leaves the rest of the overview byte-identical still covers that content.
`TestOverlay` and the four `TestRewriteRefs_*` tests write `minimalOverview` with the Card Index slugs they vary, through `writePlanFiles`; each reads the same Card Index line it read before, from the same written file.
No test changes what it asserts, and none is removed.
Estimate: 0 seconds added to one `tier0` run.

**ImpactSummary:** Test-only, inside planparser's external test package: one new builder and two overview helpers folded, with six callers retargeted.
