```yaml
lens: code-scope
outcome: reported
```

Task: own lens `code-scope`, tracing the diff's changes to the goal points of the board entry. The record has no `Added after Discussion` entries.

**Decisions (goal points)**
- **G1:** a farm run goes in its tier's language, with no hand-set name in `gate.farm.toolchains`.
- **G2:** the packages and toolchains offered are derived from the tiers, and a Python tier of a hub with another first language gets its wheels.
- **G3:** an unreadable toolchain keeps only that language's tiers at home, and the kept-off check judges the tier's language.
- **G4:** a farm or caller of an earlier build keeps working.
- **G5:** it holds for any mix of languages, whichever `gate.scoper` names, and for later rows; the code that chooses between them names no language.
- **G6:** a test over every row of the table proves it, so a new row is covered with no edit.

**Changes, each with the decision it traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `farmLanguage(cfg, tier)`, `leaseRequest`, `farmPrograms`, `worktreeTree.toolchains` (`farmlanguage.go`, `farmroute.go`, `farmattempt.go`, `farmskips.go`) | G1 |
| 2 | `TierFarmLanguages`, `FarmLanguages`, `OfferPackages` (`gateslot/farmfacts.go`) | G2, G5 |
| 3 | `farmDependencies`, `dependencyToolchain` | G2 |
| 4 | Over-cap dependencies of a language that only another tier names are left out (`farmlanguage.go`) | Forced by 3, which would otherwise let one language's list bar another's tiers |
| 5 | Reads kept per language (`farmReads`), `farmBar`, `dependencyCause`, `languageBuildLine` | G3 |
| 6 | `anchorProvision`, `rereadAnchorToolchains`, `listenerDrainCause` | G2, G3 |
| 7 | `farmlisten` `provisionedFor`, `toolchainRefusal` | G1, G3 |
| 8 | `keepOffsOf(run)`, passed through route, placement, handover and rerun; `awaitPeersAhead` per run; the listener-start message in `run.go` | G3 |
| 9 | `farmserve` `admitLease`, `admitHub`, `admitRow`; `RowRefusals`; the leaser's row refusal | G3 |
| 10 | `Pairing.OtherRows`, `LeaseRequest.Row`, `peerservice.Hub.OtherRows`, `hubfacts.go`, all optional | G3 and G4 |
| 11 | `peercli` `linkedLanguages`, `keptOffStays`, `noFarmCause` | G3 (`internal/peercli` is in the entry's `touches`) |
| 12 | `checkFarmRunsBeside`, `checkEveryRowBeside` | G6 |
| 13 | Other changed and added test rows, and the `Row` field in the fallback test | Forced by 1, 3, 6, 7, 9, 10 and 11 |
| 14 | Docs, `template.yaml`, `keynames.go`, doc comments, `PATTERN-language-table.md`, the study's preamble and index entry | Forced by 1 to 11 |

No change traces to none.

**Decisions, each with the changes that build it**
- G1: 1, 7
- G2: 2, 3, 6
- G3: 5, 6, 7, 8, 9, 10, 11
- G4: 10
- G5: 1, 2, 3, 6, 8. No language name appears in the production code that chooses.
- G6: 12, in part (see finding 1)

**Findings**

1. **MEDIUM, `scope`: `internal/gatecli/farmroute_test.go:162-215` (`checkFarmRunsBeside`).**
   - **Summary:** the per-row proof the operator asked for leaves out the dependencies a tier sends (G2).
   - **Evidence:** the helper marks every language's `dependencyOnce` as done and calls `leaseRequest(run, nil)`, so `farmDependencies` never runs over the table's rows. That function's language choice, `dependencyToolchain`, is covered only by hand-named rows in `TestFarmDependencies` (go, dotnet, python). A new row whose dependency kind reads the toolchain version could therefore lose its packages as another tier's language with no test failing.
   - **What is covered:** the per-row tests do check the bar, the kept-off rule, the request's language and row, and the offered languages and system packages.
   - **Fix:** extend `checkFarmRunsBeside` to check, for each row, that `dependencyToolchain` returns the worktree's versioned toolchain for every language a tier names. No new test function is needed.

**Checked, no finding**
- `internal/machinesetup/report.go:228` still reads only the scoper and `gate.farm.toolchains`. The study gives machine setup to task 6, not task 8, so its absence here is not a scope gap.
- An earlier farm judges a new caller by the hub's own row. G4 asks only that such a pair keeps working, and `docs/gate-farm.md` states the limit.

**Tool calls (2)**
- The place table and task list of `docs/research/hub-several-languages.md`: my context held only the lines that match "farm" or "ask 8", not which task owns machine setup.
- The `machinesetup` and `machinecli` docs, `docs/getting-started.md`, the diff stat of those packages and the board's slugs: my context held the code but not whether the diff or another task covers them.

I created no throwaway repository.
