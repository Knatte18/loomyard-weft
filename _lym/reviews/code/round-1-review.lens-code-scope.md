```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I trace every change in the diff to a goal point of the board entry, and back.

**Decisions** (goal points under `## Goal`; the record has no `Added after Discussion` entries)

- **G1**: a tier may set `scoper` and `build`, defaulting to the hub's; a hub of one language changes nothing.
- **G2**: hub languages are derived, `gate.scoper` first; `covers` joins only tiers of one language.
- **G3**: a build runs once per distinct command and directory, also in the green record, red-first checkout and unused-imports check.
- **G4**: each tier line writers are given names the tier's language.
- **G5**: `PATTERN-language-table.md` changed to match.
- **G6**: until `gate-scope-per-language` lands, a tier whose scoper is not the hub's runs whole.
- **G7**: holds for any combination of languages and any future row. Languages are read from the table and none is named in the choosing code. A test over every row proves it, with no edit for a new row.

**Per change**

| change | traces to |
|---|---|
| `Tier.Scoper`, `Tier.Build`, `decodeBuild`, `WithDefaultDir`, `CheckDirs`, `template.yaml` keys | G1 |
| `HubLanguages`, `LanguageOf`, `OfHubLanguage`, `TierNumbers`; tier scoper and `covers` checks in `tierchecks.go` | G2 |
| `BuildID`, `BuildOf`, `BuildsOf`, `DistinctBuilds`, `execution.builds`, `farmBuildKey` | G3 |
| `checkBuildsAgree` (equal command and dir must share env and `timeout_min`) | forced by G3: one run can heed only one of them |
| Build names in timeout, closing, blocked, budget and farm-skip lines; `TimeoutKeyName` and the last commit's key-name fix | forced by G3: there can be several builds |
| `green.go` `fingerprint` | G3 |
| `green.go` `carriesPackages`, `nestedOf` | forced by G6: package carry and nested modules belong to the hub's row |
| `redfirstcheckout.go` running each build of the tiers; `worktreebuild.go` taking a step | G3 |
| `redfirst.go` keeping only hub-language tiers | forced by G1 and G6: a tier can now be of another language, and judging per language is the study's task 7 |
| `unusedimports/step.go`, `loomcli/formatstep.go`, `LanguageBuilds` | G3 |
| `TiersValue` tier lines and the "hub's languages" line | G4, G2 |
| `tierlanguage.go`, `hubKeptTiers` in every derivation, `withOtherLanguageTiers`, `withoutHubExtras` | G6 |
| Hub-language filters in `cardtiers.go`, `nestedmodules.go`, `dotnetscope.go`, `run.go` (tmux refusal) and `tiers.go` (guard step) | forced by G6 |
| `hubModuleTier`, `lowestHubTier` in `gomodule.go` and `guardscan.go` | forced by G7: `gate.scoper` may name a language that tier0 and tier1 are not of |
| `tierFailedRun` reading `LanguageOf(run.tier)` | forced by G1 |
| `hubBuildLine` in the farm causes | forced by G1: the hub's language may have only a tier's own build |
| `checkEveryRowBeside`, `checkOtherLanguagesBeside` | G7 |
| Other test rows and signature updates | forced by G1, G3, G4, G6 |
| `pattern/PATTERN-language-table.md` | G5 |
| `docs/languages.md`, `docs/overview.md`, `docs/dotnet-hub.md`, package docs, `languages.yaml` comment | forced by G1 to G6 |
| Study status and its line in `docs/research/README.md` | forced: tasks 2 and 4 are now done |

No change traces to nothing. The study's later tasks (3, 5 to 10) are not started here.

**Per decision**

- G1, G2, G3, G4, G5, G6: built by the changes above.
- G7: the general code is built, and `tierlanguage.go`, `buildstep.go` and `tierchecks.go` name no language. The proof is only partly built; see the finding.

**Findings**

1. **MEDIUM, `scope`**, `internal/gatecli/scopekind_test.go`, `checkOtherLanguagesBeside`
   - **Summary:** the every-row test the operator asked for does not run a row's own scope derivation beside other languages.
   - **`computeScope` evidence:** it is called with `tiers: others` only, so no hub-language tier is kept. `deriveTierShares` (`internal/gatecli/tierlanguage.go:65-67`) therefore never calls `scopeKindOf(cfg).derive` for any row.
   - **Mixed-call evidence:** the narrowed share of tier0 is a literal in the test, passed straight to `withOtherLanguageTiers`. Only the computed form is used, so `--base`, `--card` and scope `all` with `diff_only` or `--tier0-base` run for no row.
   - **Consequence:** a new row whose derivation gave targets to another language's tier would still pass, although the goal says "Prove it with a test that goes over every row of the table, so a new row is covered with no edit".
   - **Fix:** extend this same helper so that `computeScope` runs with tier0 listed beside the others, in a temporary repository with a change, for the computed and card forms. It should assert that every other tier is whole.
   - **What the tests do prove:** config load, derived languages, `covers`, tier lines and distinct builds (`checkEveryRowBeside`), and planning, build blocking and farm keys (`checkOtherLanguagesBeside`).

**Tool calls** (5 of 6; no throwaway repository created)

1. The record's `## Goal`, the diff stat and the study's headings: the summary held the goal only in part, and no per-file stat.
2. The diff of the docs, pattern, template and the smaller `gatecli` files: the summary described these hunks without their text.
3. The study's design A and task list: needed to map changes to tasks 2 and 4 and to the later tasks.
4. The rest of call 2's output, which had been cut to a preview.
5. The diff of the two every-row tests and of `tiers.go`, `keynames.go`, `runlog.go`, `farmskips.go`, `failurereport.go`: the summary only described them.
