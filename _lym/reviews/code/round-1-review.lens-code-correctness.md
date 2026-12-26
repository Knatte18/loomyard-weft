```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `a490f18d5..HEAD`. I read the code only; I ran no build or test.

**Cases run**

`internal/gateslot`

| Function or branch | Case | Result |
|---|---|---|
| `BuildStep.ID`, `Name`, `KeyName`, `keyPath`, `withDefaultDir` | zero step, `a/` against `a`, own step, undeclared step | correct |
| `BuildOf`, `BuildsOf`, `DistinctBuilds`, `declaredBuilds` | no build anywhere, undeclared number, repeated step | correct |
| `LanguageBuilds` | language with no tier, hub language, nil builds | correct as documented |
| `checkTiersTogether` | unknown scoper, undeclared covered tier, `shared_build` with an own build only | correct |
| `checkBuildsAgree` | unset dir against the written anchor dir | **not correct, finding 1** |
| `decodeBuild` | empty mapping, missing command, `timeout_min` 0 | correct |
| `LanguageOf`, `OfHubLanguage`, `HubLanguages`, `scoperOf`, `planSpelling` | tier with no scoper, tier naming the hub's own row, row with no glyph alphabet | correct |
| `TimeoutKeyName`, `BuildTimeoutLine`, `ownBuildTier` | `build`, `build of tier3`, `tier3` | correct |
| `CheckDirs` | no build declared, own build with a missing dir | correct |

`internal/gatecli`, scope and planning

| Function or branch | Case | Result |
|---|---|---|
| `hubKeptTiers`, `hubTiersAmong`, `lowestHubTier`, `hubModuleTier` | undeclared tier, `tier0` of another language, no hub-language tier | correct |
| `deriveTierShares` | no hub tier kept, unknown card id, derive error | correct |
| `withOtherLanguageTiers`, `noneScope` | whole/whole, narrowed hub scope, inert diff, `--card`, no parent base | correct |
| `ownPackageTiers` | batch key with `tier0` of another language | **not correct, finding 2** |
| `tier0BaseScope`, `narrowDiffOnlyTiers`, `narrowTiersByDir` | `tier0` of another language, other-language `diff_only` tier, fallback to whole | correct |
| `planTierRuns`: share, held, noCode, noTests, checkout build | other-language tier under each | correct |
| `planTierRuns`: importers vet run | `tier0` of another language | **not correct, finding 3** |
| `planTierRuns`: guard groups | other-language tier, marked and unmarked; undeclared tier | correct |
| `scopeInvocations` | one-target kind under another hub row | correct |
| `tagTiers`, `withEditedTiers`, `unrunEditedTestLines`, `nestedModuleDirs`, `unrunProjectLines`, `lowestTierReaching` | other-language tier declared | correct |
| `goModuleOf`, `guardScanDir`, `tmuxTierRefusal` | no hub tier, `tier0` of another language | correct |

`internal/gatecli`, builds and records

| Function or branch | Case | Result |
|---|---|---|
| `runBuild`, `buildOutcome`, `buildPlan`, `reportBlocked` | nil map, refusal, failure, crash rerun, unwritten log (`recordNotWritten` is non-empty, so the tier still blocks) | correct |
| `callFailures.addRun`, `stopsCall`, `--stop-on-fail` label | two failed builds, one build blocking two tiers | correct |
| `farmBuildKey`, `farmBuild`, `besideFarm`, `rerunOnLocalSlots`, `rerunAfterFarm`, `budgetRerun` | no hub build, own build, failed build | correct |
| `hubBuildLine` | no build | correct |
| `greenRun.fingerprint`, `carriesPackages`, `nestedOf`, `wholeBase` | own build, other-language tier | correct |
| `readsGoTests`, `getsGoNotices`, `tierFailedRun` row | Go tier under another row, and the reverse | correct |

Red-first and unused imports

| Function or branch | Case | Result |
|---|---|---|
| `runRedFirst` tier filter | key with no hub-language tier | correct |
| `ensurePackages` | no build, first of two fails, all pass | correct |
| `ensurePackages` | builds pass but make nothing, tier has its own build | **not correct, finding 4** |
| `BuildWorktree` | unset dir | correct |
| `Step.Run`, `checkableGroups`, `buildsChecking`, `Step.build` | no build, two languages sharing a build, first build fails | correct |
| `formatStepOf` | unset dirs | correct |

**Findings**

1. **MEDIUM, `design`, `internal/gateslot/config.go`, `decodeConfig` calling `checkTiersTogether`.** The check that equal builds agree on env and `timeout_min` runs before default dirs are filled in.
   - Case: `gate.build {command: b, timeout_min: 3}` with no dir, and `gate.tiers.tier1.build {command: b, dir: ".", env: {X: 1}, timeout_min: 4}`, in a hub anchored at `.`.
   - At load the IDs are `{b, ""}` and `{b, "."}`, so nothing is refused.
   - `runTest` then applies `WithDefaultDir`, and both IDs become `{b, "."}`. The first tier's build runs, and the other tier counts as built by a step with another env and timeout.
   - `DistinctBuilds` drops one of the two in the same way for red-first and unused imports.
   - Evidence: `internal/gateslot/tierchecks.go` `checkBuildsAgree`; `internal/gateslot/buildstep.go` `ID` and `withDefaultDir`; `internal/gatecli/run.go:118`; `internal/lymcwd/anchor.go:48-52` (the root anchor is `.`).
   - Fix: compare again once the anchor dir is known, or treat an unset dir as the anchor in the check.

2. **MEDIUM, `design`, `internal/gatecli/scope.go:558` `ownPackageTiers`.** In a Go hub whose `tier0` is of another language, the batch key runs no test of the packages that depend on the cards.
   - Case: `gate.scoper: go`, `tier0` python, `tier1` go, batch key listing both.
   - `hubKeptTiers` gives `[1]`. `gatecore.OwnPackageTiers` narrows every tier above `tier0` that does not cover it, on the premise that `tier0` runs the dependents. So `tier1` gets the cards' packages alone.
   - The dependents in `sc.modules` reach no run, because the python `tier0` runs only its own tests.
   - The card key's line, "--gate batch runs the packages that depend on them", is then false too.
   - Evidence: `internal/gatecore/guards.go` `OwnPackageTiers` (`tier.Number == 0`); `internal/gatecli/scope.go:393-414`.
   - Fix: let the lowest hub-language tier keep the dependents.

3. **LOW, `design`, `internal/gatecli/tiers.go:291`.** The importers vet run always takes `tier0`'s env, parallel and `timeout_min`, even when `tier0` is of another language.
   - Case: the same hub, under the card key. `go vet` of the importers runs with the python tier's env, so a `GOFLAGS` or `CGO_ENABLED` set on the Go tiers is missing.
   - The diff moved the scope's module dir to `hubModuleTier` but left this reader on tier 0.
   - Evidence: `internal/gatecli/tiers.go:460-487` `vetStepRun`; `internal/gatecli/tierlanguage.go:47`.

4. **LOW, `design`, `internal/gatecli/redfirstcheckout.go`, `ensurePackages`, last refusal.** The way forward names the wrong key when the tier has its own build.
   - Case: python `tier0` with its own build that passes but makes no `.venv`.
   - The message says `gate.tiers.tier0.build` passed but made none, then says to make `gate.build` create it. That key does not affect the tier.
   - Evidence: `internal/gatecli/redfirstpython.go:40-41` and `internal/gatecli/redfirsttypescript.go`, `buildWayForward`, both with `keyName(buildKey)`.

**Tool calls**
1. Diff of `green.go`, `farmbeside.go`, `farmroute.go`, `copies.go`, `budget.go`, `farmfault.go`, `farm.go`, `gomodule.go`, `runlog.go`, `keynames.go`, `tiers.go` and `config.go`: my context held only a summary of these hunks.
2. Diff of `build.go`, `run.go`, `closing.go` and `tierrun.go`, plus `writeRecord`: I needed the old behaviour and what an unwritten record returns.
3. `green.go:175-420` and the study's farm lines: matching and carry rules, and what the study leaves to later tasks.
4. The saved output of call 1, which came back cut off.
5. `anchor.go:40-75` and `green.go:420-620`: the anchor's value at the root, and `wholeBase` and `subtract`.

I created no throwaway repository.
