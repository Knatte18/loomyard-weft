```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions** (the answer key is a decision record alone, and it holds no `Added after Discussion` entries)

- **G1:** a whole run of a .NET tier whose `all_targets` names several projects must no longer put them all into one `dotnet test` command, which fails with MSB1008. The example tier in `docs/dotnet-hub.md` is such a tier.
- **G2:** if the whole run is split, `recordPass` and `subtract` must take a pass as whole when several invocations together ran every word of `all_targets`.
- **G3:** the alternative to G1 and G2 is to refuse several projects and name a solution file in the guide.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `tiers.go` `scopeInvocations`: one invocation per word of `all_targets` under `oneTargetPerInvocation` | G1 |
| `tiers.go`: a value holding a word that starts with `-` stays in one invocation | G1, as a limit on the split; see finding 1 |
| `tiers.go`: explicit targets reuse `oneTargetEach` | forced by the split; behaviour unchanged |
| `green.go` `ranAllTargets`, used in `recordPass` | G2 |
| `green.go` `ranAllTargets` in `carriesOverInert`, and `carriedWhole` in `subtract` | G2; `carriedWhole` keeps a module's entry and its run logs from being listed once per project |
| `gatecore/green.go` comments on `RanAllTargets`, `CarriesOverInert` and `EntryForPass` | forced by G2 |
| `scopekind.go` and `gatecli/doc.go` comments | forced by G1 and G2 |
| `docs/dotnet-hub.md`: split, options, farm and solution-file text | forced by G1; the solution-file advice also matches G3's guide wording |
| `tiers_test.go`: two expectations changed, one row renamed, one row added for the option case | forced by G1 |
| `green_integration_test.go`: new rows and the `Whole` and `reusedFrom` assertions | forced by G2 |

Explicit targets that name every project of `all_targets` in order now also record a whole pass. This follows from G2's joint judgement, so it is not separate scope.

**Decisions to changes**

- **G1:** built by the `scopeInvocations` split and the guide text, except for the case in finding 1.
- **G2:** built by `ranAllTargets`, `carriedWhole` and their tests.
- **G3:** not built, correctly, because the entry offers it as the other way and the diff took the split.

No change is without a decision or a traced change that forces it.

**Findings**

1. **LOW, class `scope`**, `internal/gatecli/tiers.go`, `scopeInvocations` (the `HasPrefix(word, "-")` condition)
   - **Summary:** a value naming several projects plus an option, such as `A.csproj B.csproj -c Release`, still goes into one command and still fails with MSB1008. Both ways the entry offers, splitting or refusing, would remove that failure. The diff does neither for this value and only documents it.
   - **Evidence:** `internal/gatecli/tiers.go:369-378`, and `docs/dotnet-hub.md:55-56`, which says such a value "goes into one command, which fails when it names several projects".
   - **Weight:** the entry's own case, two project paths and no option, is fixed. The remainder is documented and is no regression.

**Tool calls:** none. **Throwaway repositories:** none.
