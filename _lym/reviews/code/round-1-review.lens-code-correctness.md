```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch in the diff on a concrete case.

**Per function or branch: case run, verdict**

- **`TestWorktreeCreate_ForksFromTheBeam` setup** (`primeName` removed; `heldAtFinalize` and `wantHeldRefusal` hoisted above the subtests): the closures are unchanged and `primeName` has no remaining use. Correct.
- **`RunArmedFromTheBeamForksTheMemberFromItWhileThePrimeIsDirty`**
  - Case: "armed" is wired from `ResolveBattenPrime(b)`. That returns the prime (`refusal.go:74`), so the acting worktree is the one the old "m" subtest used.
  - `beamForkParent` returns "b". `Add` with a named parent logs the parent's dirt and refuses none (`fabricengine/add.go:364`), so the README dirt does not block it. The origin's parent worktree is "b".
  - Correct.
- **`MemberResumedOverACompletePairWhileItsBeamHoldsLosesThePair`**
  - Case 1, whole test run: "armed" holds a complete pair from the previous subtest, so the complete branch runs (`wire.go:1056`). `refuseHeldMember` takes one hold, removes the pair and returns the refusal: takes and releases are 1/1, the refusal carries all four strings and the pair is gone. Correct.
  - Case 2, the subtest run alone under `-run` (or after the previous subtest failed before its create): "armed" has no pair. `Add` takes one hold and `refuseHeldMember` takes a second, so the count is 2/2 against the wanted 1/1. The test fails with a hold-count message that does not name the missing pair. Correct only in sequence.
- **`TaskOfAGroupingProjectForksFromThePrime`**: case is `beamForkParent(h.Location, "grouped", probe)`. `ParentBeam` gives "" because g is not a beam (`beamfork.go:29-31`), so it returns "", nil and never calls the probe. The README is no longer restored to clean, but no create runs here or in any later subtest that forks from the prime ("left" is refused before `Add`). Correct.
- **`commitPrimeBattenRecords`**: moved verbatim; the error paths (`WriteSeed`, marshal, mkdir, write, commit, `!committed`) all end in `Fatalf`. Correct.
- **`setRunSettings`**: extracted verbatim from the old local closure; a config-load or upsert failure ends in `Fatalf`. Correct.
- **`stepSeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords`**
  - Row loop: on an error the zero `StepResult` gives a readable `Fatalf`. A wrong producer or a non-Done outcome also fails, which is stricter than the old Worktree-Create-only check.
  - `seedEntryStatus` overwrites the prime batten status that `commitPrimeBattenRecords` committed for the same slug, leaving it uncommitted. The deleted leak step did the same in the same order, so this is unchanged.
  - The bootstrap `WriteSeed` changed from `Fatalf` to `Errorf`, so the status and config assertions still run after it fails. Correct.
  - Real `ResolveStatus`/`ReadStatus`: status-lock directory missing → `Errorf`; read error → `Errorf` followed by the `found` check; found → `Errorf`. Correct.
  - Local-layer and config-change checks are unchanged except that they reuse the one `origin`. Correct.
- **`stepSeedChild_RunSettingTheLocalLayerClosesStandsItStuck`**: the closed key `darn.verify` gives Stuck with the reason strings, no darn local file and no child seed. It now runs over a prime holding the merged step's committed records, but every assertion is keyed to its own slug or to `SelfRunID` in its own pair. Correct.
- **`stepFourRowRun_SeedsChildCommitsAndTearsDown`**: case is one darn task with slug `batten-four-row`. The body is unchanged apart from the constants. Correct.

**Findings**

1. **LOW, design.** Location: `internal/battencli/beamfork_integration_test.go:145-154`.
   - Summary: `MemberResumedOverACompletePairWhileItsBeamHoldsLosesThePair` passes only when `RunArmedFromTheBeamForksTheMemberFromItWhileThePrimeIsDirty` has already made the "armed" pair.
   - Run alone under `-run`, or after the first subtest fails, it takes the `Add` path: holds 2/2 against the wanted 1/1, a failure that does not name the missing pair as its cause.
   - The subtest neither checks that the complete pair is there beforehand nor names its dependence on the earlier subtest. The function comment at line 80 states the reuse only in general.
   - Evidence: `wire.go:1056-1068` (complete branch, one hold), `wire.go:1122` and `wire.go:1138` (`Add` hold plus removal hold), `beamfork_integration_test.go:151`.

No other correctness findings.

Tool calls:
1. `refusal.go:64-95` and a grep of `fabricengine/add.go` for its dirt checks. My context lacked the rest of `ResolveBattenPrime` and where `Add` checks prime dirt for a named parent.

No throwaway repositories created.
