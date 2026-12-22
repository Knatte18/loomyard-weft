```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens over the round-2 decision record: attack its claims and bounds.

**Claims attacked**

| Claim | Result |
|---|---|
| D3 step 1: with the fixer cap at zero, a failed summary reaches the spent-fixer halt | Held: `rec.Spent >= FinalizeFixAttempts` is `0 >= 0` |
| D3 step 3: a parent moved during the unlocked merge is merged again and gated under the lock | Held from the code read; not run |
| D3 step 4: ahead or diverged stops before any merge into the parent | Held: `syncParent` precedes `mergeAndGate` and the parent merge, and the task-branch exception is stated |
| D3: dropping the leftovers test pays for steps 1–4 (654 and 467 calls "measured alone") | Held as a direction. The two sum to 1,121, above the package's 1,073, so the shared hub build is probably counted in both and the saving is somewhat under 654. |
| D4: a cancel wrongly read as under way skips the busy refusal | Held: `teardown.go:763` is the reading's only production use. The dropped held-lock and undecodable rows err toward "alive", which keeps the refusal. |
| D5: engine flows hold merge behaviour once `TestCommand_MergeScenario` goes | Held for behaviour. `MergeStageResolvedRule` has 0% coverage from `fabricengine`, but `mergeresolve.go:139` calls the engine verb, and the conflict step of `TestFinalize_OverRealHub` sets up a real conflict for that resolver. |
| D7: `RefuseAddParent`, `CodeTipReadKept` and `TakeoverSlugs` stay reached | Consistent with the coverage run over kept tests, where none reads 0%. That run took the tests untrimmed. |
| D7: each listed "otherwise unreached" rule is at 0% in both runs | Held, except `CodeTipFromTransition`, as the record says |
| D2 against D7's "Goes" list: no unreached rule loses its table | **Broken**, finding 1 |
| D9: no production caller of `Push`, `PushCoalesced` or `ErrPullRebaseFailed`; `HasUnpushed`, `PushLockPath` and `rebaseRetryTriggers` are used | Held. `gitrepo/doc.go:118` names the error, which "stale mentions" covers. |
| D9: reversed upkeep loses a queue outcome, not a landing | Held: `Backstop` calls `WriteLanding` before it reads the entry (`queue.go:432-443`) |
| D10: `namedConfigKeys(module, keys, beamLanding)` has all its inputs | Held: `unnamedBeamKeys` derives from `beamLanding` alone (`finalize.go:913-917`) |
| D12: `--slug` isolates the row | Held: the unfiltered report gives other figures (fabriccli 3,054, landingshed 1,119, pairteardown 2,529) |
| D12: the tier2 row covers the lower tiers | Held by inference: the pairteardown tier2 baseline is 2,172 against 1,906 at tier1, and landingshed's is equal at both |
| D12: "more git calls" is an exact, repeatable bar | **Doubtful**, finding 2 |

**Findings**

1. **LOW, consistency**, `_lym/discussion/decision-record.md:323-325`
   - Summary: D7 sends "the other teardown result texts" away, though D2 keeps a table for a pure rule nothing else reaches.
   - Counterexample: `TeardownNotice` and `TeardownWayForwards` read 0% in both coverage runs. Their only test calls are inside `TestFailedTeardownSteps`, whose rule D7 keeps. Dropping those assertions leaves both unreached by the tests measured. `TeardownWayForwards` fills the way forward of a pending-teardown record.
   - Evidence: `internal/fabriccore/teardownjob_test.go:110-114`; `internal/fabricengine/pendingteardown.go:43`; `internal/fabricengine/remoteteardown.go:392`.
   - Fix direction: name both as asserted in the kept `FailedTeardownSteps` table, or state them as an exception to D2.
   - Limit: tests of other packages were not measured.

2. **LOW, design**, `_lym/discussion/decision-record.md:519-522`
   - Summary: D12 bars a part on any rise in git calls, but the count may vary by a few calls between runs.
   - Counterexample: fabriccli shows 2,733 at tier1 and 2,735 in its tier2 baseline, and the package has no tier2 test. A part that removes only tier0 tests, such as F1, could then read two calls higher and be given up.
   - Evidence: `lym gate report --slug revert-landing-fabric-cut`, the `package_costs` rows of `internal/fabriccli`.
   - Fix direction: let a rise be settled by a repeated run before the part is given up.
   - Limit: I did not establish that both figures come from the same tree, so the variation is inferred, not proven.

I found nothing BLOCKING.

**Tool calls** (5; no throwaway repository created)
- Uses of `cancelling`, and the body of `configChangeNotice`: earlier output cut off the key list and did not show other users of the reading.
- Callers of the dead push code, `merge-stage` and the teardown text functions: the earlier caller search was only previewed.
- `landingqueue` `Backstop` and `Prune`: one hop beyond D9's order claim, not read before.
- `lym gate report` rows for this slug, the revert slug and no slug: needed to test D12's slug and repeatability claims.
- Callers of `MergeStageResolved` and the conflict step's shuttle: needed to test D5's rationale.
