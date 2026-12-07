```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what reads, asserts or describes it, and check whether the diff leaves any of it wrong.

**Per change: the affected set, and whether it is covered**

- **`csharpResignTargets` → `resignTargets`, filter now reads `ResignsMembers` alone** (`internal/batcher/boundary.go`)
  - Covered: the callers at `boundary.go` `renameBoundaries` and `dag.go` `buildCardGraph`; the `boundary.go` file header and function docs; `internal/batcher/doc.go`.
  - Not covered: the exported `Batch` doc comment in `internal/batcher/dag.go:47` and `:56`, which still says "a C# member" and "C# re-sign".
  - Covered: test names in `dag_test.go:218,255` and `cost_test.go:263,270` still say "C#", but their fixtures are csharp plans, so they stay accurate.
- **`ParseMintedCSharpID` removed; `Plan.ParseMintedID` and `planKind.parseMintedID` added** (`plankind.go`, `glyphref.go`)
  - Covered: callers `targetdirs.go:301` and `resign.go:98,134` (grep finds no other reference); `planparser/doc.go:136`; the `plankind.go` header.
- **`TargetHolds` fallback now behind the plan kind**
  - Covered: callers `failuretrace/trace.go:109,129` pass plans unchanged; `targetholds_test.go` has go and none rows only, and none relied on the C# fallback.
- **`alphabetCode.resignAccepted` and `resignWay` signatures gain `plan`**
  - Covered: the registry entries in `alphabet.go:56-84`; the Go and Python implementations in `alphabet.go`; the C# implementations and call sites in `resign.go`.
- **`glyph-malformed` hint text** (`validate.go` `otherAlphabetsHint`)
  - Covered: `validate_test.go:2405-2423` asserts the backticked `language: csharp`.
  - Covered: no other test, stencil or doc asserts the old wording "it is a C# glyph"; the checks spec's `glyph-malformed` bullet describes no hint.
  - Covered: `planparser/doc.go` gained the hint sentence.
- **`rename-namespace-pair` gate (`slashFreeSelfNamesNoPath`) and detail (`language: %s`)**
  - Covered: no test outside `validate_test.go` asserts the detail, and grep finds no "under csharp" assertion; `loom-plan-csharp-spec.md:63` describes the trigger, not the wording; `doc.go:142-144` is updated.
- **Alphabet scan and the `PATTERN-language-table` change**
  - Covered: the `PATTERN.md` entry matches the declared text verbatim, as does the background's summary line; the background's new "Glyph alphabets" section matches the test's exempt list (`alphabet.go`, `plankind.go`) and its row-coverage subtest.
- **`typescript.yaml` lens set**
  - Covered: the loader embeds `sets/`; `config_test.go` iterates every set and requires all four.
  - Covered: no doc or config comment lists the available sets (`lenses/doc.go:15` and `template.yaml:15` describe `sets/` generically); the configcli refusal lists the shipped layers dynamically.
- **Commit messages and departures**: none of the three commits carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.

**Findings**

1. **LOW, consistency**, `internal/batcher/dag.go:47` and `:56`
   - Summary: the exported `Batch` doc comment still states the re-sign boundary in C# terms ("names a C# member the earlier card re-signs", "whose C# re-sign it names"). The rule now runs for any plan kind that re-signs members, and the diff updated the matching wording in `boundary.go` and `doc.go` but not here.
   - Evidence: `dag.go:47` and `:56` in the grep output, against diff piece 002 (the `boundary.go` and `doc.go` hunks).
   - Fix: say "a member the earlier card re-signs" and "whose re-sign it names", as `boundary.go` now does.

No other member of an affected set is left wrong. The declared PATTERN change landed.

Tool calls:
1. Grep for stale references to the removed names and changed messages, and for tests outside `validate_test.go` asserting the changed checks. My context held no repository-wide search for them.
2. Grep the specs and stencils that describe `rename-namespace-pair` and `glyph-malformed`. My context lacked those docs.
3. Read the checks spec's `glyph-malformed` bullet, to see whether it quotes the hint. That text was not in my context.

I created no throwaway repositories.
