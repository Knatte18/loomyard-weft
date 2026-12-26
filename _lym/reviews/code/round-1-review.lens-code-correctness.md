```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over `81f3798b9..HEAD`.

**Cases run**

`scopeInvocations` (`internal/gatecli/tiers.go`):

| Case | Result |
|---|---|
| `A.csproj B.csproj`, dotnet, `{targets}`, whole | Two invocations in `tier.Dir`, in order. Correct. |
| One word | One invocation, as before. Correct. |
| `All.sln -c Release` | One invocation. Correct. |
| `All.sln /p:Configuration=Release` | Two invocations. **Wrong, finding 1.** |
| Whitespace-only `all_targets` | No invocations. **Wrong, finding 2.** |
| Command without `{targets}` | `oneTargetEach` is false, so one invocation. Correct. |
| go, python, typescript, rust or none scoper | Not split. Correct. |
| Explicit targets | `oneTargetEach` equals the old inline condition. Behaviour unchanged. |
| `noCarry`, or `noTests` without a shared build | Returns the split `runsWhole`. Correct. |

`ranAllTargets` (`internal/gatecli/green.go`):

| Case | Result |
|---|---|
| Uncovered module | False. Correct. |
| A partial invocation in the module | False. Correct. |
| One project of two | False. Correct. |
| Same projects in another order | False, so the pass is only left unrecorded. Safe. |
| Repeated word (`A A`) | The run makes both, so they are equal. Correct. |
| Tier module plus a nested module | Each key is judged on its own invocations. Correct. |

`subtract`:

| Case | Result |
|---|---|
| Whole entry, two invocations of one module | Both dropped, runs named once. Correct. |
| Inert carry found | One `inertCarried` entry, the second invocation skipped. Correct. |
| No entry | Both kept. Correct. |
| Go package parts | `carriedWhole` stays unset, path unchanged. Correct. |
| Run that may not reuse | Returns early with all invocations. Correct. |

`carriesOverInert`:

| Case | Result |
|---|---|
| Whole run split in two | Qualifies. Correct. |
| Any partial sibling | Refused. Correct. |
| `IsAncestor` error | Counts as not an ancestor, so the tier runs. Safe. |

`recordPass`:

| Case | Result |
|---|---|
| Two projects passed | Two writes of the same whole entry. `joined` replaces the first, so one entry stays. Correct. |
| First project fails | Exit is non-zero, so `RecordsPass` refuses and nothing is written. Correct. |
| Go remainder with carried packages | `CarriedPackages > 0` still routes to `CheckWhole`. Correct. |
| First write fails | Logged, and the loop goes on. Correct. |

`gatecore.CarriesOverInert` and `gatecore.EntryForPass`: only comments changed.

**Findings**

1. **MEDIUM, design.** `internal/gatecli/tiers.go:373`, `scopeInvocations`.
   - **Summary:** the option test knows only a leading `-`, but `dotnet test` also takes MSBuild switches spelled with `/`, such as `/p:Configuration=Release`.
   - **Effect:** `All.sln /p:Configuration=Release` ran as one valid command before the diff. It now runs `dotnet test All.sln` without its property, then `dotnet test /p:Configuration=Release` with no project. The second command fails with `MSB1003` when the tier's directory holds no project or solution. When it holds one, it runs that one instead.
   - **Evidence:** `tiers.go:371-378`. I ran both forms on SDK 10.0.116 in an empty directory. `dotnet test /p:Configuration=Release` gave `MSB1003`, so the word was read as a switch and not as a project. `dotnet test All.sln /p:Configuration=Release` gave `MSB1009` with `Switch: All.sln`, so there the project was `All.sln`.
   - **Fix note:** an absolute Unix path also starts with `/`, so a bare `/` prefix test would be wrong. `/<name>:` or `/<name>=` tells a switch apart.

2. **LOW, design.** `internal/gatecli/tiers.go:373-378`, `scopeInvocations`.
   - **Summary:** a whitespace-only `all_targets` now makes a whole run of a dotnet tier pass without running anything.
   - **Effect:** `strings.Fields` gives no words, so the split leaves `runsWhole` nil. `runListed` then says "the scope is empty" and the tier passes with no test. Before the diff the value gave one invocation with no target, so `dotnet test` ran the project or solution in the tier's directory.
   - **Evidence:** `internal/gateslot/tiers.go:321` refuses only `""`, so `" "` loads. `internal/gatecli/run.go:650-657` handles a run with no invocation, and the `runTierCommands` doc says such a run "passes at once with nothing discovered".
   - **Fix note:** split only when there is more than one word.

**Tool calls**

1. Ran `dotnet test` with a `/p:` switch, with and without a project, in the empty scratchpad directory. My context did not show how the CLI reads a `/` word. I created no files or repositories.
2. Read the rest of `decodeTier` and searched `internal/gateslot` for `AllTargets`. My context stopped before the end of the validation, and finding 2 depends on no later check refusing a blank value.
