---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:8
    summary: The stencil still says unconditionally that a line naming tests skipped for a program not on the farm's PATH is no failure, while a run failed for a carried program prints such lines, and the new bullet's "that line" has no clear referent.
    fix: "In contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md, narrow the sentence at lines 8-9 to a run that passed, e.g. \"A line naming tests skipped for a program not on the farm's PATH, in a run that passed, is no failure:\", keeping its second line unchanged. In the bullet at line 15, replace \"holding that line\" with \"holding the line that says the run fails\", so it names the `... so it fails; way forward: ...` line failOnCarriedToolSkips prints (internal/gatecli/farmroute.go:452)."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmwire/dependency.go:29
    summary: The new programs table declares the toolchain program names go and dotnet a second time beside farmserve's dotnetProgram constant and farmlisten's runToolchain literals, so the program name per language now lives in more than one place.
    fix: "Make farmwire's Language.Program the one declaration of these names: in internal/farmserve/dotnet.go, drop the `dotnetProgram` constant and use `farmwire.LanguageDotnet.Program()` at its uses; in internal/farmlisten/language.go, pass `farmwire.LanguageGo.Program()` and `farmwire.LanguageDotnet.Program()` to runToolchain in place of the \"go\" and \"dotnet\" literals (lines 62, 99, 104). Unverified: that farmserve/dotnet.go already imports farmwire; add the import if not."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:416
    summary: farmPrograms puts the hub language's Program() into the list without the empty-string guard the toolchains loop has, so a hub language whose programs row were missing would put "" in the list and fail every skip whose reason names no program.
    fix: "In farmPrograms (internal/gatecli/farmroute.go:415-423), start from an empty list and append the hub language's program under the same `if program != \"\"` guard the toolchains loop uses, e.g. loop over `append([]farmwire.Language{farmLanguage(cfg.Scoper)}, toolchain languages...)` with that guard."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmroute_test.go:238
    summary: "The row \"a test file's name is not read as the program\" passes for any parser that reads anything but go from its tmux reason, so it does not check what its name says and mostly repeats the row for a program the farm run lacks."
    fix: "In TestFailOnCarriedToolSkips, rename the row to say what it checks, \"a not-found-on-PATH line names its program\", and keep it with the goHubWithDotnet config and reason `a_test.go:9: dotnet not found on PATH; set X to override`, want exit 1 and line holding `carry dotnet on PATH`, so the row pins the `not found on` form reading a carried program. Unverified: that the row fails once pattern 3 of missingProgramPatterns stops reading that form."
---

The diff makes the change the board entry asks for.
A passing upkeep farm attempt now fails when a test skipped for a program the farm run carries.
The carried list comes from the hub's scoper language and `gate.farm.toolchains`, and the language-to-program map is a table keyed by language.
The farm proof the added entry asks for ran once.
`.lym/gate/detach/2325b44126cfa4e0/1796383093971219434-780291/request.json` and its stderr show the upkeep call on `farm:septim`.
In it, tier1 passed 7, and tier2 passed 1 and skipped the root-mode test for `newuidmap`, a reason that names why a nested root-mode farm cannot start.
The change description bears these out.

### [MEDIUM] Board-tidy stencil keeps an unconditional no-failure rule for tool-skip lines

**Location:** `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:8`

**Issue:** Lines 8-9 tell the agent that a line naming tests skipped for a program not on the farm's PATH is no failure and gets no note.
A run that `failOnCarriedToolSkips` fails prints exactly such lines: its own failing line and `report`'s `toolSkipLine` (`internal/gatecli/run.go:787-789`).
The new bullet at line 15 asks for a `bug` note "holding that line", and the nearest line the step names is the no-failure one.
The two rules contradict for one output.

### [LOW] Toolchain program names declared in a second place

**Location:** `internal/farmwire/dependency.go:29`

**Issue:** `internal/farmserve/dotnet.go:19` already declares `dotnetProgram = "dotnet"`, and `internal/farmlisten/language.go` runs `"go"` and `"dotnet"` as literals.
The new `programs` table repeats them instead of becoming their one source.
Judged LOW rather than BLOCKING: a toolchain's executable name is fixed by its vendor, so it is no name that can go stale under `PATTERN-code-conventions`' named-constant rule, and the table itself is the keyed-row form that rule's language clause asks for.

### [LOW] Hub language's program enters the list unguarded

**Location:** `internal/gatecli/farmroute.go:416`

**Issue:** `skippedProgram` returns "" for a reason that names no program.
`scoperLanguages` and farmwire's `programs` are separate tables, and a language in the first but not the second would put "" into `farmPrograms`' list.
Every skip whose reason names no program would then fail the pass.
Unreachable today, since both tables hold Go and .NET, but the toolchains loop already guards the same case.

### [NIT] A test row's name claims more than it checks

**Location:** `internal/gatecli/farmroute_test.go:238`

**Issue:** The row named "a test file's name is not read as the program" feeds a `tmux` reason to a Go hub.
No parser could read `go` from `a_test.go:9:` that would not also be caught elsewhere, and the row's outcome equals the "program the farm run lacks stands" row.

## Focus verdicts

- runFarm applying the check on every passing attempt: not a defect.
  For a call other than an upkeep call with no `--host`, `farmRerunCause` already returns a cause for any passing result with tool skips, so `failOnCarriedToolSkips` sees only failing results or ones with no tool skips there, and returns them unchanged.
- The failed result through `checkBudget` and `report`: not a defect.
  It sets ExitCode 1 and Outcome `failed` and adds a cause line, the same fields `checkBudget` sets for a budget finding.
  `budgetOnly` stays false, `toolSkipped` keeps the green record off, and `addFailedRuns` takes the line.
- `skippedProgram`: the three patterns read every skip wording in the repository's tests correctly.
  A wording the patterns cannot read leaves the skip standing, as the change description decides.
- No language named in code: met; see F2 and F3 for the table's duplication and guard.
- Farm proof: met, as above; no skip or test change was needed.
- Test economy: one table test, expected values are literals, no duplicate of `TestFarmRerunCause`; see F4.
- Docs and stencil: `docs/gate-farm.md` and `farmdoc.go` match the code and name no tooling; see F1 for the stencil.

## Rejected

- Lens code-affected-set's BLOCKING rating of the program-name duplication: kept as F2 at LOW, for the reason given there.
- Lens code-tests' missing test of the `runFarm` wiring: the wiring guards no data loss or record corruption, so under the rubric's test economy a missing test for it is no finding, and the fix would add a slow farm integration case.
- Lens code-correctness' finding that `farmPrograms` counts a listed toolchain the listener could not read: the change description makes this a deliberate choice, the goal allows a config key as the source, and the failing line names that cause and the `--host local` way forward.
- Lens code-correctness' NIT on wordings like `dotnet: not on PATH`: no such wording exists in the repository, and leaving an unreadable reason standing is the stated design.
