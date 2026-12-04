```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run:**
- **`skippedProgram`, empty reason:** no pattern matches, so it returns `""`. Correct.
- **`skippedProgram`, `    a_test.go:9: dotnet is not on PATH`:** pattern 2 needs `no ` and fails; pattern 3 reads `dotnet`. Correct.
- **`skippedProgram`, `exec: "go": executable file not found in $PATH`:** pattern 1 reads `go`. Correct.
- **`skippedProgram`, `exec: "/opt/dotnet/dotnet": …`:** `filepath.Base` gives `dotnet`. Correct.
- **`skippedProgram`, `no bash found on PATH`:** pattern 2 reads `bash`. Correct.
- **`skippedProgram`, `go toolchain not on PATH`:** pattern 3 reads `go` and skips past `toolchain`. Correct.
- **`skippedProgram`, `dotnet not in PATH` with no `$`:** pattern 1 needs `\$PATH` and fails; pattern 3 reads `dotnet`. Correct.
- **`skippedProgram`, `` `dotnet` is not on PATH ``:** the trim removes the backticks, giving `dotnet`. Correct.
- **`skippedProgram`, `tmux not found on PATH: exec: "tmux": …`:** pattern 1 reads `tmux`. Correct.
- **`skippedProgram`, `lymbin: … needs newuidmap, which is not on PATH: exec: "newuidmap": …`:** pattern 1 reads `newuidmap`. Without the exec part, pattern 3 would read `which`, which stands harmlessly. Correct.
- **`skippedProgram`, `dotnet: not on PATH` and `dotnet SDK not found on PATH`:** these read `dotnet:` and `SDK`, so the skip stands even though `dotnet` is carried. This is the "unreadable reason stands" design; no reason of this form exists in the repo (the earlier grep found none). NIT below.
- **`skippedProgram`, a pattern 3 match of only quote marks:** the trim leaves `""`, and `filepath.Base("")` returns `"."`, which no program list holds. Harmless.
- **`failOnCarriedToolSkips`, exit 0 and no tool skips:** returns the result unchanged with an empty line. Correct.
- **`failOnCarriedToolSkips`, exit 2 with a carried skip:** returns early and keeps exit 2. Correct.
- **`failOnCarriedToolSkips`, exit 0 but timed out:** returns early. Correct.
- **`failOnCarriedToolSkips`, two `dotnet` skips with `programs` = [go, dotnet]:** the program is named once and both skips are counted ("2 tests … (first …)"). It sets exit 1 and outcome `failed`, appends the line to the log and the causes, and returns the line. Correct.
- **`failOnCarriedToolSkips`, `programs` holding `""` while a reason names no program:** the skip fails, and so would every such skip. This cannot happen today but has no guard. Finding 2.
- **`failOnCarriedToolSkips`, slice aliasing:** the appends to `log` and `causes` may share the caller's backing array. The caller reassigns `result` and the test rows are independent, so no state goes wrong. Correct.
- **`runFarm`, the new branch:** `result, line = …` assigns to the outer `result`, so nothing is shadowed.
  - On a non-upkeep call, a pass with tool skips already gets a rerun cause from `farmRerunCause` and never reaches the check. A pass without skips is a no-op and a failing result returns early, so in effect only an upkeep pass with no `--host` is judged. Correct.
  - After the run is failed, `checkBudget` still runs. With exit 1 already set, a finding leaves `budgetOnly` false, as it should.
  - `report` then prints `toolSkipLine` with exit 1 ("so those tests did not run"), records no green pass, and `addFailedRuns` takes the causes, the new line among them. Consistent with a failure that is only a budget finding.
- **`farmPrograms`, zero config:** scoper `""` maps to Go, giving `["go"]`. Correct.
- **`farmPrograms`, toolchains `["rust"]`:** `Program` returns `""`, which is left out. Correct.
- **`farmPrograms`, a .NET hub with toolchains `["dotnet"]`:** gives `["dotnet","dotnet"]`, a duplicate that changes nothing. Correct.
- **`farmPrograms`, toolchains `["dotnet"]` on a hub machine where the listener cannot read `dotnet`:** the listener leaves the toolchain out (`farm.go:196-200`), yet `farmPrograms` still counts `dotnet` as carried. Finding 1.
- **`Language.Program`, an unknown language:** returns `""`. Correct.

**Findings:**

1. **LOW**, class `design`, at `internal/gatecli/farmroute.go:413-423` (`farmPrograms`).
   - **Summary:** `farmPrograms` counts every language in `gate.farm.toolchains` as carried even when the listener left that toolchain out of the farm run's provision. The doc comment says these are the programs the run "has on PATH", which is false in that case. When the hub machine cannot read a listed toolchain, every upkeep pass with such a skip fails, though the farm run truly lacks the program.
   - **Evidence:** `farm.go:189-205` (`farmExtraToolchains` skips an unreadable language with only a warning) and `farmroute.go:413-416`.
   - **Mitigation:** the change description records this as a deliberate choice, and the failing line names the cause and the `--host local` way forward.
2. **LOW**, class `design`, at `internal/gatecli/farmroute.go:416`.
   - **Summary:** the hub language's program goes into the list without the `!= ""` guard the toolchains loop has. `skippedProgram` returns `""` for a reason that names no program, so a hub language present in `scoperLanguages` but missing from farmwire's `programs` table would fail every skip whose reason names no program.
   - **Today:** both tables hold Go and .NET, so this cannot happen yet. Nothing ties the two tables together.
   - **Evidence:** `farmroute.go:106-118`, `farmroute.go:416` and `438-441`, `internal/farmwire/dependency.go:29-38` (diff hunk).
3. **NIT**, class `design`, at `internal/gatecli/counters.go:118-123` (diff lines 21-25, `missingProgramPatterns` pattern 3).
   - **Summary:** a reason with punctuation or a word between the program and `not on PATH` reads the wrong token. For example, `dotnet: not on PATH` reads `dotnet:` and `dotnet SDK not found on PATH` reads `SDK`, so the skip of a carried program stands silently.
   - **Today:** no test reason in the repo has this form (from the earlier grep of skip reasons), and the design leaves an unreadable reason standing.

I made no tool calls and created no throwaway repositories.
