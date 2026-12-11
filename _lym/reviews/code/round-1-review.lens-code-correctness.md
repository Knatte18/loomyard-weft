```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the revert diff. I ran each changed function or branch on one concrete case.

**Function and branch list**

- `narrowedGate` (`internal/landingshed/finalize_narrowing.go:26`) — correct in all three cases.
  - Case `mergedUpToDate`=true, scope all, `treePasses`=[`echo darn-write`], trusted change: `overDiff`=true and `tier0Base` stays empty, so the result is the `--diff` call.
  - Case `mergedUpToDate`=false, `mergeInBase`=`""`: neither branch is taken and the result is the key's call as it is.
  - `narrowedGate` works on a copy of `fz.gate`, so a narrowing never sticks to `fz.gate`.
    The fixer (`finalize.go:1302`) and the fix review (`finalize.go:1376`) therefore verify with the call as it is, which matches the doc comment and the test row `tier0Narrowed + "," + own`.
    5199821a0 set `fz.gate.overDiff` on the field itself; that is now gone.
- `changeTrustsNarrowing` (moved word for word) — correct.
  - Case `BeamRecord` non-nil: returns false.
  - Case `TaskHead` returns an error: logged, returns false.
  - Case `ChangedPaths` returns an error: logged, returns false.
  - Case `GateNarrowingTrusted` returns (false, nil): logged, returns false.
- `verifyGate.passedByAnotherCall` — correct in all four cases.
  - Case `command` is nil: returns false.
  - Case `treePasses` returns an error, such as the `noRepo` row's HeadTree failure: logged, returns false.
  - Case passes=[`own`, `own --diff`, `own --tier0-base base-1`]: each is excluded by `!=own` or the `own+" "` prefix, so it returns false.
  - Case `other -- -run TestA`: excluded by `" -- "`.
- `gateCall` switch — correct.
  - Case `overDiff` with `tier0Base` empty: `DiffCall`.
  - Case `tier0Base`=`base-1`: returns `echo finalize --tier0-base base-1`.
  - `narrowedGate` never sets both, so the order of the cases does not matter.
- `newVerifyGate`'s `treePasses` — correct.
  - Case HeadTree fails: the error propagates.
  - Case an old-format record: `PassesOnTree` returns nil, and `passedByAnotherCall` returns false.
- `verifytree.PassesOnTree` — correct.
  - Case an empty record: nil.
  - Case two entries, only one on the tree: one command, in record order.
- `gatecore.Tier0BaseApplies` and `Tier0BaseShares` — correct.
  - Case kept tiers [1]: does not apply.
  - Case inert: tier0 gets `{}` and the others are whole.
  - Case `Derived.Whole`: `Whole`=true, `Shares` nil, and the fallback line is printed.
- `gatecli` `tier0BaseScope` and the `computeScope` all-branch — correct.
  - Case `sc.whole`=false (an inert-only diff from the merge base): `tier0BaseScope` is skipped and the empty scope stands.
  - Case `cfg.Tier(0)` returns an error: wrapped and returned.
  - Case `DeriveTargets` returns a guard-scan error: the guard refusal.
  - Case `DeriveTargets` returns another error: wrapped, with the way forward.
  - Case explicit targets with `--tier0-base`: a notice line, then `scopeTargets`.
- `flagShapeRefusal` and `gateKeyRefusal` for `--tier0-base` — correct.
  - Case no `--gate`: refused.
  - Case `--diff` and `--tier0-base` together: refused.
  - Case a key whose scope is not all: refused.
- `testRequest.words` — correct.
  - Case `tier0Base`=`abc`: adds `--tier0-base=abc`.
  - Case empty: adds nothing.
- `newBudgetPolicy.droppable` — correct.
  - Case finalize with `tier0Base` set: false.
  - Case adopt: false, which is the behaviour before 5199821a0.
- `hubUpkeepCall` — correct.
  - Case LoadConfig fails: `""` plus the wrapped error, which `upkeepCall` logs before returning `""`.
  - Case `GoExtras` is false: `("", nil)`, which gives the no-upkeep fragment.
  - Case go scoper: the rendered upkeep call.
- `tidyUpkeepStep` — correct.
  - Case `call`=`""`: the no-upkeep stencil, with no values to fill.
  - Case `call` set: `upkeep_call` is filled, matching the stencil's `{{.upkeep_call}}` marker.
- `adoptcli` `checkGateKey`=`"adopt"` — correct: the same literal that `goReadGates` holds.

**Findings**

None in this lens.

Outside this lens: when the merge-in brought no parent commits onto a tree another verify passed, the restored `--diff` path still narrows tiers 1 and 2 at Finalize. The other verify can be darn-write's scope-`own` verify. The handler and the scope lens own whether that conflicts with the board entry's "tiers 1 and 2 run over the whole tree again".

**Tool calls**

1. A grep in `internal/landingshed` for reads of `fz.gate`, `mergedUpToDate` and `mergeInBase`, to confirm that the fixer and the fix review use the un-narrowed `fz.gate`. My context held only the diff hunks, not those call sites.

I created no throwaway repository.
