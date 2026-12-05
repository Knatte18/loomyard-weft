```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked each changed function and branch by hand with concrete inputs.

**What I ran, function by function**

- **`planparser.CardCSharpSeeds`**
  - csharp plan with cards that carry no target groups: `plan.kind()` maps the csharp kind to `seedsCSharp` true, the loop finds nothing, and it returns `nil, true`. The caller passes those empty seeds on to `dotnetScope` as before. Correct, and the old behaviour is unchanged.
  - Go plan with `.go` and glyph refs: returns `nil, false`. Before this change the glyph `internal/x#Foo.Bar` seeded the type `Foo`. Correct.
  - Plan with `Language` "": `PlanRow` maps it to `AbsentPlanLanguage`, which is the none kind, and the call returns `nil, false`. Correct.
  - Plan whose language names no row: `kind()` returns the none kind, so `nil, false`. Correct.
  - A nil `*Plan`: `kind()` → `Row()` → `p.Languages()` reads `p.languages` and panics. The one caller, `readCards` (`internal/gatecli/scope.go:914-935`), never returns a nil plan with a nil error, so nil cannot arrive. No defect, under the trust-the-caller rule.
- **`gatecli.deriveDotnetScope`, `--card` form, unseeded branch**
  - Go plan: it prints the reason through `printLine(call.request.stderr, …)` and returns `scope{form: card, whole: true}`. `forTier` (`internal/gatecli/scope.go:109`) finds no `tiers` entry, so every tier keeps `whole` true. That is the same shape `deriveWholeScope` returns for `--card`.
  - `unrunProjectLines` sees no modules, so it prints no lines, which is right for a whole run.
  - `dotnetScope`'s `--card` branch never read `green`, so returning early drops no green-record handling.
  - Correct.
- **`deriveDotnetScope`, `--card` form, seeded branch with seeds nil**: same path as before through `dotnetScope` and `DeriveCards`. Unchanged.
- **`deriveDotnetScope` on a `readCards` error**: the error is returned before the seeds call. Unchanged and correct.
- **`deriveDotnetScope`, computed and `--base` forms**: they skip the new block, so nothing changes. Correct.
- **Fallback line with an empty language**: it prints `the plan's language "" seeds no C# targets`. The text is right but unhelpful; see the finding below.

**Findings**

- NIT, consistency, `internal/gatecli/scopekind.go:96`
  - For a plan with no `language:`, the fallback line prints `the plan's language ""`. The plan actually resolves to the table's absent plan language row, `none`, so the line names an empty string where a reader would expect a row name.
  - Evidence: `internal/langtable/langtable.go:412-414`, where `PlanRow` maps "" to `AbsentPlanLanguage`, and `internal/gatecli/scopekind.go:96`, which formats `plan.Language` raw.

No BLOCKING or MEDIUM findings under this lens.

**Tool calls**
1. Read `scope.forTier` and `langtable.PlanRow`. My context lacked how a scope with `whole` set and no `tiers` resolves per tier, and how an empty plan language resolves to a row.

I created no throwaway repositories.
