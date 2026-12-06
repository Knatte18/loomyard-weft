---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The fixer deferred it. The range still moves only the farm decisions; scopes_integration_test.go, test_integration_test.go and detachfront_integration_test.go are untouched, and the change description gives 75.6 s at tier1 and 67.0 s at tier2 against the Goal's 20 s and 30 s."
  - id: F2
    status: resolved
    answer: "report.md's outcome block and the README.md index entry both carry the gatecli clause, and it matches the diff."
  - id: F3
    status: resolved
    answer: "TestFarmBar holds every base row again, each asserting its base cause text, plus the inherited-slot and copies rows."
  - id: F4
    status: resolved
    answer: "TestListenerDrainCause is back in farm_test.go unchanged from the base and calls listenerDrainCause with call-level facts."
  - id: F5
    status: open
    answer: "The outside-hub, farm-off, no-listen-address and missing-token refusals are back, and checkNoListenerStartsWithoutBothFarmKeys covers run.go's listener start. The corrupt-token refusal that F5's summary names is still dropped, so nothing runs runFarmListen's TokenInvalid path."
  - id: F6
    status: resolved
    answer: "gate.slots=1 is now set before rig.pair, and no flow after it writes the default layer. The flows pass at tier1 on the gate (82 tests, 53.7 s)."
  - id: F7
    status: resolved
    answer: "The bullet now ties the crash's onset to the cut in heavy-tree units, as commits 3a47b3115 and fa1524166 do. The fix left summary.md lines 79 and 81 stating the 2-of-6 rate twice."
  - id: F8
    status: resolved
    answer: "The table marks each failed run, and the summed-time claim rests on the passing runs. Two runs per tier on the final commit are still missing; that re-measure belongs to F1's fix."
  - id: F9
    status: resolved
    answer: "MayStartListener's doc now states only the four facts the function checks."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: internal/gatecli/scopes_integration_test.go
    summary: The diff moves only the farm decisions and misses the Goal's targets of 20 s at tier1 and 30 s at tier2. The change description reports 75.6 s and 67.0 s in the passing runs, against 55-69 s and 63-68 s on the base.
    fix: "Carry the same split to the package's non-farm decisions. Move the decisions that scopes_integration_test.go, test_integration_test.go and detachfront_integration_test.go now drive through live hubs into code that does no I/O, test them as tier0 rows, and keep a few broad tests over a shared rig for what only a live rig shows. Then re-measure on the final commit with the Goal's command, `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`, two runs per tier, and put both in _lym/landing/summary.md. The fixer deferred this as a task of its own, so the parent chooses between two options: open that rewrite, or accept the figures reached against the Goal's targets. Unverified: which of those files' decisions can move without I/O; neither the review nor the change description names them."
  - id: F2
    carries: F5
    severity: MEDIUM
    class: design
    location: internal/gatecli/farm_integration_linux_test.go#TestFarmListenAuthenticatesTheFarm
    summary: The base's two corrupt-token listen refusals, a truncated token and a non-hex one, are still dropped with no Loosened-Check trailer. No test now runs runFarmListen's classification of a corrupt token (the errors.As on *fs.PathError that picks TokenInvalid) or the refusal it prints. TestEnsureFarmToken calls the token reader directly, and TestListenRefusal sets Token by hand.
    fix: "In TestFarmListenAuthenticatesTheFarm, after the os.MkdirAll of filepath.Dir(tokenPath) and before the os.WriteFile of the valid token, put back the base's loop. For each of \"11\" and strings.Repeat(\"zz\", 32), write the value to tokenPath with mode 0o600 (t.Fatal on error), then call requireRefusal(t, lym, prime, \"listen\", \"holds no farm token; way forward: remove that file\"). Each pass runs the built lym once and starts no farm. In _lym/landing/summary.md, replace 'It drops the corrupt-token refusals, which `TestEnsureFarmToken` covers.' with a sentence saying the test keeps them. Unverified: that the restored rows fail when runFarmListen's errors.As switch is miswired. A swap of TokenUnreadable and TokenInvalid would print 'cannot read the hub's farm token', which lacks the wanted text."
---

### [BLOCKING] The gatecli rewrite stops at the farm decisions and misses the Goal's time targets

**Location:** internal/gatecli/scopes_integration_test.go

**Issue:** The Goal asks for the package's decisions to move into I/O-free code, with targets of 20 s at tier1 and 30 s at tier2, measured two runs per tier on the final commit.
The range rewrites only the farm side, into `internal/farmcore`, and leaves the three non-farm integration files as they were.
The change description reports 75.6 s and 67.0 s in the passing runs.
It measured at `fa1524166`, not at the final commit `97a63aa9f`, and it has one passing run per tier.
The fixer deferred the finding, and no `Added after Discussion` entry settles it.

### [MEDIUM] The corrupt-token listen refusal is no longer reached through `lym gate farm listen`

**Location:** internal/gatecli/farm_integration_linux_test.go#TestFarmListenAuthenticatesTheFarm

**Issue:** `runFarmListen` now sorts a failed token read into `farmcore.TokenUnreadable` or `farmcore.TokenInvalid` with `errors.As(err, &unreadable)`, then prints the refusal for the bar `ListenRefusal` returns.
The base test drove a truncated token and a non-hex token through the built binary and asserted the refusal.
The diff removes that loop.
`TestEnsureFarmToken` checks only the reader's error text, and `TestListenRefusal` checks only the bar from hand-set facts, so the classification and the `ListenTokenInvalid` refusal now have no test.
No commit in the range carries a `Loosened-Check:` trailer for the removal.
The rest of F5 is fixed: the outside-hub, farm-off, no-listen-address and missing-token refusals are back, and `checkNoListenerStartsWithoutBothFarmKeys` covers `run.go`'s `MayStartListener` wiring.

## Focus answers

- `TestFarmBar` and `TestListenerDrainCause` both call the gatecli functions with call-level facts and assert each cause text, so a miswired `RunFacts` or `DrainFacts` field fails a row.
  The exception is `RunFacts.InHub`: every `TestFarmBar` row builds a non-nil pool, as the base did.
- The listen refusals and the no-listener checks are reached through the binary, except the corrupt token (F2 above).
- `TestFarmFlowsOnOneLiveFarm` sets `gate.slots` and declares every tier before `rig.pair`, and no flow after that writes the default layer.
  The modules flow now restores `go.mod`, `pkg/p_test.go` and `go.sum` when it ends.
  I ran `lym gate test --tier 1 ./internal/gatecli -- -count=1 -run '^(TestFarmFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmListenAuthenticatesTheFarm|TestFarmBar|TestListenerDrainCause)$'`, which ran on the farm: 82 tests, 81 passed, 1 skipped, wall 53.7 s, exit 0.
- The decisions in `scopes_integration_test.go`, `test_integration_test.go` and `detachfront_integration_test.go` are not in I/O-free code (F1).
  The change description states the tier1 and tier2 times reached against the Goal's targets.
- `report.md`'s outcome block and its `docs/research/README.md` index entry both carry a gatecli clause that matches the diff.
- The change description's .NET crash bullet matches the commits on when the crash appeared, and its figures table marks each failed run.
- `MayStartListener`'s doc describes only what the function checks.

## Not raised

The incremental round's rule allows a new finding only at BLOCKING and only on a hunk this round changed, so the following are recorded here, not as findings:

- `TestFarmStartDue` was deleted from `internal/gatecli/farm_test.go`, and `farmcore`'s `TestStartDue` sets its facts by hand.
  No test now checks how `startFarmInBackground` (`internal/gatecli/farmssh.go`) builds `StartFacts` from the listener's state record and the start stamp: `len(record.Farms) > 0`, `record.Redialing(now)` and `now.Sub(lastFarmStart(paths))`.
  This is the same kind of loss F3 and F4 fixed for `farmBar` and `listenerDrainCause`, and no `Loosened-Check:` trailer names it.
- `farmcore`'s `TestListenerDrain` repeats `TestListenerDrainCause`'s eight rows, which reach every drain value through `listenerDrainCause`.
- `_lym/landing/summary.md` states the crash rate of 2 of 6 runs twice, at lines 79 and 81.
