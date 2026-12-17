```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set, rerunning the searches behind F1, F3 and F4 against the changed cards.

**Findings left unchecked:** F2 (ruled by the parent) and F5, F6, F7 (single sites, not sets). F1 was checked from context only.

**1. LOW: the F4 set is wider than the three comments card 1 now names**
- Changed text: card 1, "The comments of `RequireImportPath`, `TestTierTags_OneTierPerTestFile` and `TestTierPurity_UntaggedTestsSpawnNothing` name `tiercheck.Require`".
- Other text still gives `tiergate.Require` as the only way a test names its tier:
  - `internal/impactset/guards.go:50` and `:222`
  - `internal/impactset/only.go:29`
  - `internal/impactset/tiertests.go:2` and `:55`
  - `internal/loomcli/linttiers.go:28`
  - `internal/loomshed/testtier.go:23`, a way-forward string printed to a plan writer
  - `internal/gatecli/stepsdoc.go:47` and `:62`, `cardtiers.go:278` and `:313`, `doc.go:148` and `:694`
  - the `internal/tierlint/` line at `docs/overview.md:454`
- `guards.go:252` (`RequiredTier`) is already under Edit and the package docs are covered. The other sites have no card instruction.

**2. LOW: card 21's grep does not find every unrooted walk**
- Changed text: card 21, "`grep -rn 'scankit.Walk(t, scankit.Options{' … | grep -v 'Roots:'` finds these walks."
- It misses walks that pass an `opts` variable: `cmd/lym/{baretemp,nocgo,llmtier,interactivespawn,tmuxisolation}_test.go` and `internal/fslink/linkcalls_enforcement_test.go`.
- The next paragraph refers to the temp directory, link and test main scans, which are among the missed ones.
- I found no missed line that needs a new counterpart. `llmtier_test.go:163` needs an `llmkit` import, which a module file cannot make. The sentence's claim is still false.

**F1:** no uncovered member in lym's test code. `ModuleRequireImportPath` (card 1) still spells the module path as a literal, but production `impactset` cannot import `scankit`, so I raise no finding.

**F3:** apart from finding 2, I found no further failure line that needs a module counterpart.

**Tool calls (2 of 6):**
- Grepped `tiergate` prose and strings across code, docs and `pattern/`. My context held only the three files the review named.
- Grepped failure lines that name lym owners, and other tree walks, in `cmd/lym`. My context held only part of those lines.

No throwaway repositories created.
