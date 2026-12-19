```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each branch the diff adds or changes against a concrete boundary or failure input.

**Cases run**

| Function or branch | Case run | Result |
|---|---|---|
| `Run.gateRecheckDue` / `gateRecheckDueAt` | zero `last`; 4s; 5s | correct (`clock.Now()` is now read even for a zero `last`, with no effect) |
| `Run.handleGatedBoundary` / `decideGateBoundary` | pending with `failedAt=-1`; pass; terminal; `fails==attempts`; budget left | correct, with no out-of-range index and the same fall-through to re-prompt |
| `heldRepromptCount` | 4 with no input box; 4 with an input box; nil `busy` | correct |
| `Run.evaluateGate` entry declaration check | `Final` set on a must-pass entry | correct |
| `gateEntryStateBefore` | `Attempts` 0; after a stop; `PassOnCap` at cap | correct, and the `Passed=false` rule per state is unchanged |
| `gateResultState` and the state switch | pending must-pass; terminal pending; terminal passed; terminal `PassOnCap`; failed with a findings write error | correct, same order and same errors |
| `Run.expiredTurnEnd` / `chooseTurnEnd` | no tasks; gated with files before the bound; ungated with files; ungated, no files, nil turn end; hold | correct (`unawaitedShellsPastBound` is now read eagerly and has no side effect) |
| `Run.switchAtLoadLimit` | engine with no switcher or no reader; not limited; switch error; true; false | correct, and a nil reader is never called |
| `Run.switchAccountAtLimit` | covered; not limited; switch error; waits; relaunch declined; relaunch fails for another reason | correct, `handledOffset` is restored on decline |
| `limitAsksSwitch`, `limitActionOf` | each fact combination above | correct |
| claude `sliceBreach` / `sliceReason` | count error; short file; stat error; unread; earlier read of unknown time; mtime equal to read time | correct |
| codex `sliceBreach` / `sliceReason` | unrecorded; unresolved path; count error; short; stat error; earlier read | correct |
| `runSandboxProbe` / `sandboxProbeAnswer` | exit 0; exit 1 with and without output; context ended; missing binary; signalled | correct |
| `fakeReed` `OnAddStrand`, `OnStatus`, `OnRemoveStrand`, `OnSendKey`, `StatusErrQueue`, and the reshaped hiders | the replaced wrappers' cases | behaviour matches; failed `Status` calls are now also logged in `CallLog`, and no case I checked depends on that |
| New root flows and rule tables | scripted paths | nothing found |
| claude `TestHookCommands_RunUnderTheirShell` rows | shared stubs written before `t.Parallel`; per-row stubs | the per-row writes already existed in the replaced tests |
| codex `TestHookCommands_RunUnderSh` rows | serial env rows first; `creelCases` stub write | one finding below |

**Findings**

1. **MEDIUM, `design`**, `internal/shuttleengine/codexengine/hookcmd_test.go`, `creelCases`.
   - **Summary:** each parallel `Creel_` row now writes its own executable `lym` stub and runs it while sibling rows fork. A sibling's child can inherit the open write descriptor, so the stub's exec fails with "text file busy" and the row flakes.
   - **Change from before:** the replaced `TestCreelHookCommands` wrote one shared stub before its subtests started.
   - **Evidence:** the `writeExecutable(t, filepath.Join(dir, "lym"), …)` call inside `row`'s `run`, and `t.Parallel()` per row in `TestHookCommands_RunUnderSh` (diff piece 066). The deleted `hookrun_test.go` shows the single `bin` write. The comments in the claudeengine `creelStopRows` and `creelMailRows` name this exact hazard and write their stubs before going parallel.
   - **Fix:** write the one stub in `creelCases(t)` before the rows run, and give each row its own `calls` path through `FAKE_CALLS`, which it already does.

No production-code defect found: every moved rule behaves as before.

Tool calls:
1. Read `handleGatedBoundary`, `expiredTurnEnd`, `unawaitedShellsPastBound` and the tail of `runSandboxProbe`: the diff pieces showed only the changed hunks, not the surrounding control flow.
