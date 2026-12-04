```yaml
lens: code-affected-set
outcome: reported
```

Task: review lens code-affected-set, covering what the diff's changes force outside the lines it touches.

**Affected set per change**

- **`farmwire.Language.Program` and the new `programs` table** (`internal/farmwire/dependency.go:29-39`)
  - Its only caller is `farmPrograms` (`internal/gatecli/farmroute.go:415-423`).
  - Other code already declares the same program names: `internal/farmserve/dotnet.go:19` has `const dotnetProgram = "dotnet"`, and `internal/farmlisten/language.go:62,99,104` has the literals `"go"` and `"dotnet"`. None of them uses the new table. This is not covered (F1).
- **`skippedProgram` and `missingProgramPatterns`** (`internal/gatecli/counters.go`)
  - Callers: only `failOnCarriedToolSkips`.
  - Inputs: the skip reasons that `counters.go:484-485` collects from each test's latest line.
  - The repository's skip wordings (`tmux not found on PATH`, `dotnet is not on PATH`, `go toolchain not on PATH`, the newuidmap lookup error) are each read correctly. Covered.
- **`failOnCarriedToolSkips` in `runFarm`: the new exit 1 and outcome `failed`, the line on stderr, and the line in the log and causes**
  - `checkBudget` (`budget.go:205-240`) already handles a result that has failed: it keeps exit 1 and leaves `budgetOnly` unset.
  - `report` (`run.go:757-810`) still prints `toolSkipLine` with its "so those tests did not run" wording, and `addFailedRuns` takes the causes. `toolSkipped` blocks the green record (`run.go:662`).
  - `gatecli/doc.go:462` says a pass with such skips is not recorded, which still holds.
  - All covered.
- **The new behaviour of the `gate.farm.toolchains` key: listing a language now fails a skip for that language's program**
  - Readers and descriptions: `gateslot/config.go:111-113`, `gateslot/template.yaml:86`, `docs/overview.md:1104`, `docs/gate-farm.md:143-144`.
  - They describe what the key provisions, and that is unchanged. The consequence is documented in `docs/gate-farm.md:158-159` and `farmdoc.go`. Covered.
- **Upkeep-pass documentation**
  - `docs/gate-farm.md:153-160` is updated. Covered.
  - The `farmdoc.go` package doc is updated. Covered.
  - The `runFarm` doc comment is updated. Covered.
- **Board-tidy upkeep stencil** (`contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`)
  - The new bullet was added, but the unconditional sentence at lines 8-9 was not narrowed. Not covered (F2).
  - No test asserts its prose; the `grep` for the stencil text in tests found none.
- **Rule documents**
  - No PATTERN changes were declared, and the diff makes none.
  - `PATTERN-gate-farm` is unaffected, since what travels to the farm is unchanged.
  - `PATTERN-code-conventions` "No hard-coded choice": a table keyed by language is compliant.
  - `PATTERN-code-conventions` "Named constants": see F1.
- **Commit messages and trailers**
  - The single commit `da06a3a2b` has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
  - The entry is labelled `enhancement`, so no `Root-Cause:` trailer is required.
  - The message's claims match the diff.

**Findings**

**F1: BLOCKING, design.** Location: `internal/farmwire/dependency.go:29-33`.
- Summary: the new `programs` table declares the toolchain program names `"go"` and `"dotnet"` a second time. `internal/farmserve/dotnet.go:19` already holds `dotnetProgram = "dotnet"`, and `internal/farmlisten/language.go:62,99,104` runs the same names as literals. This conflicts with `PATTERN-code-conventions` "Named constants": one named constant, declared once and referenced everywhere, never a repeated literal.
- Fix: make `Language.Program` the one source. `farmserve`'s `dotnetProgram` and `farmlisten`'s `runToolchain` calls should take the name from `farmwire.LanguageDotnet.Program()` and `farmwire.LanguageGo.Program()`.
- Judgement call for the handler: BLOCKING rests on counting a toolchain's program name as "a name that can go stale". Below BLOCKING, this would be MEDIUM.
- Evidence: `internal/farmwire/dependency.go:31-32`, `internal/farmserve/dotnet.go:19`, `internal/farmlisten/language.go:62,99,104`, `pattern/PATTERN-code-conventions.md:9-11`.

**F2: MEDIUM, consistency.** Location: `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:8-9, 15`.
- Summary: the stencil still says, without exception, "A line naming tests skipped for a program not on the farm's PATH is no failure: file no note for it and do not run the call again with another `--host`". The new failing line is exactly such a line ("skipped 1 test for a program not on the PATH … so it fails"), and `report` also prints `toolSkipLine` for the same run. So the stencil now gives two contradicting rules for one output. The new bullet's "holding that line" also has no clear referent: the nearest "line" earlier in the step is the no-failure line.
- Fix: narrow lines 8-9 to a run that passed, for example "A line naming tests skipped for a program not on the farm's PATH, in a run that passed, is no failure". Name the failing line explicitly in the bullet, for example "holding the line that says the run fails".
- Evidence: the stencil at lines 8-9 and 15; `internal/gatecli/farmroute.go:452-454`; `internal/gatecli/run.go:787-789`.

**Tool calls**
1. A `grep` of the repository for other docs and tests that describe upkeep tool skips. The manifest held only the files the diff touched.
2. `gatecli/doc.go:455-470`, the upkeep docs, the stencil's Go readers and the `toolchains` docs, to see whether any reader of the changed behaviour was left stale.
3. `docs/overview.md:1098-1112`, `gateslot/config.go:108-114` and `template.yaml`, to see whether the description of the `gate.farm.toolchains` key needed the new consequence.
4. A `grep` for tests asserting the stencil's prose and for other upkeep docs. Stencil tests were not in the manifest.
5. A `grep` for the `"go"` and `"dotnet"` literals in `farmlisten`, `farmwire` and `farmserve`, to check the named-constant rule against the new `programs` table.

I created no throwaway repositories.
