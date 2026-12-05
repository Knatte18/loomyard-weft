---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/plankind.go:1
    summary: The plan kind is still described as plan-check code only, though seedsCSharp now makes it also turn on C# card-target seeding for the dotnet test scoper.
    fix: "In internal/planparser/plankind.go, reword the file header (line 1) and the planKind type doc (line 7) so they describe the plan-language code a plan kind turns on, its plan checks and the C# card-target seeding a test scoper reads, rather than plan checks alone. In docs/languages.md line 64, reword the `kind` bullet the same way, for example: \"`kind` is the plan kind: the code a plan of the language turns on, its checks beside the checks every glyph alphabet shares and the card-target seeds a test scoper starts from.\""
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/scopekind.go:96
    summary: "For a plan with no language the fallback line reads the plan's language \"\", naming an empty string where the plan resolves to the absent plan language's row."
    fix: "In deriveDotnetScope, name the resolved row in the fallback line: take `row, ok := plan.Row()` and print `row.Name` when ok, falling back to plan.Language otherwise, so a language-less plan prints its absent-language row's name. Unverified: the exported name of langtable.Row's name field; read internal/langtable/langtable.go for it before the edit."
---

The single commit gives `planKind` a `seedsCSharp` field set for the csharp kind alone, gates `CardCSharpSeeds` on it with a new `seeded` result, and has `deriveDotnetScope` run a `--card` call whole with a stated reason when the plan's kind seeds nothing.
It builds every point of the board entry's goal: the seeds field, the gate on another kind, and the empty-seed-list check, whose outcome (an empty list runs no test, so the scope runs whole) the summary and commit message state and `dotnetimpact/doc.go` bears out.

### [LOW] Plan-kind descriptions name plan checks alone

**Location:** `internal/planparser/plankind.go:1`, `:7` and `docs/languages.md:64`
**Issue:** The file header, the `planKind` type doc and the language-table doc's `kind` bullet each call the plan kind the checks a plan runs. The new `seedsCSharp` field turns on a mapping of card targets to test-scoper seeds, which is no check, so those descriptions now undersell what the registry selects.

### [NIT] Fallback line prints an empty language

**Location:** `internal/gatecli/scopekind.go:96`
**Issue:** A plan with no `language:` resolves to the absent plan language's row through `PlanRow`, yet the line formats `plan.Language` raw and reads `the plan's language "" seeds no C# targets`.

## Rejected

- Nil `*Plan` into `CardCSharpSeeds` (focus 1): `Plan.kind` → `Row` → `Languages` would dereference a nil receiver, but the one caller passes `readCards`'s plan, which is never nil on a nil error (`internal/gatecli/scope.go:914-935`); no defect under the trust-the-caller rule.
- Early whole return skipping `dotnetScope` (focus 2): `dotnetScope`'s `--card` branch never read `green`, `unrunProjectLines` reads only narrowed modules, and the returned shape matches `deriveWholeScope`'s `--card` scope; nothing is dropped.
- Stream of the fallback line (focus 3): every other `printLine(request.stderr, …)` fallback is asserted on `g.stdout` in the same test file (lines 414 and 651), so the harness captures stderr there and the new step checks the path it claims.
- Csharp plan with no seeds (focus 4): `seeded` is true and the empty list reaches `dotnetScope` exactly as before.
- Added tests (focus 5): the two planparser cases are rows of the existing table test, covering the none and go kind entries; the gatecli case is one step in the broad `TestGateTest_DotnetScopes` and guards a pass that would otherwise run no test. No redundancy.
- Commit-message claim (focus 7): "runs whole and names the reason" matches `scopekind.go:94-97`.
