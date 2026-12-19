# Card 2 — root-gate-rules

**Create:**
- `internal/shuttleengine/gaterules.go`
- `internal/shuttleengine/gaterules_test.go`
- `plan:internal/shuttleengine#gateBoundaryStep` -> `type gateBoundaryStep int`
- `plan:internal/shuttleengine#gateBoundaryFacts` -> `type gateBoundaryFacts struct`
- `plan:internal/shuttleengine#decideGateBoundary` -> `func decideGateBoundary(f gateBoundaryFacts) gateBoundaryStep`
- `plan:internal/shuttleengine#heldRepromptCount` -> `func heldRepromptCount(count int, noInputBox bool) (int, bool)`
- `plan:internal/shuttleengine#gateEntryFacts` -> `type gateEntryFacts struct`
- `plan:internal/shuttleengine#gateEntrySpecProblem` -> `func gateEntrySpecProblem(f gateEntryFacts) string`
- `plan:internal/shuttleengine#gateEntryStateBefore` -> `func gateEntryStateBefore(f gateEntryFacts) (GateEntryState, bool)`
- `plan:internal/shuttleengine#gateResultState` -> `func gateResultState(f gateEntryFacts, result GateResult) (GateEntryState, string)`
- `plan:internal/shuttleengine#gateRecheckDueAt` -> `func gateRecheckDueAt(last, now time.Time) bool`
- `plan:internal/shuttleengine#TestGateRules` -> `func TestGateRules(t *testing.T)`

**Edit:**
- `internal/shuttleengine#Run.handleGatedBoundary`
- `internal/shuttleengine#Run.evaluateGate`
- `internal/shuttleengine#Run.gateRecheckDue`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/shuttleengine/doc.go`
- `internal/shuttleengine#TestCompletionSignal_NegativeVerdictReturnSites`
- `internal/shuttleengine#TestCompletionSignal_FileContractCallSites`
- `internal/shuttleengine#maxNoInputBoxReprompts`
- `internal/shuttleengine#gateRecheckEvery`

**Intent:**
Move the root package's three gate decisions (D2) out of `wait.go` into pure functions in the new production file `internal/shuttleengine/gaterules.go`, with no change of behaviour.

- `decideGateBoundary` takes `gateBoundaryFacts`, which `Run.handleGatedBoundary` fills from what `evaluateGate` stored: whether an entry is pending, the failing entry's index (`-1` for none), whether the failure is terminal, and that entry's failure count and attempts.
  The count and attempts are read only when the index is `0` or more and stay zero otherwise, since `evaluateGate` leaves the index at `-1` after a pass or a pending result and `run.gate[-1]` would panic.
  It returns a `gateBoundaryStep`: pending, finalize (no failing entry, a terminal failure or a spent budget) or re-prompt.
  `handleGatedBoundary` switches on it and keeps every send, log, finalize and return at its site.
- `heldRepromptCount` is the busy-pane counter rule: given the count and whether the held send's `SessionBusyError` names no input box, it returns the next count (one more, or `0`) and whether the count reached `maxNoInputBoxReprompts`.
- `gateEntryFacts` holds an entry's `Attempts`, `PassOnCap`, `MayHold`, whether it sets `Final`, its failure count and whether an earlier entry already stopped the list.
  `gateEntrySpecProblem` returns the problem text of an entry that sets `Final` but is neither `PassOnCap` nor `MayHold`, or `""`.
  `gateEntryStateBefore` returns `GateEntryOff`, `GateEntryNotReached` or `GateEntryLetThrough`, or reports that the closure runs.
  `gateResultState` maps a closure's `GateResult` to `GateEntryWaiting`, `GateEntryPassed` or `GateEntryFailed`, or returns the contract problem text: pending but not `PassOnCap` or `MayHold`, terminal pending, terminal passed, terminal on a `PassOnCap` entry.
  `Run.evaluateGate` keeps the closure run, the spans, the findings write and the memo, and builds `gateEntryError(entry.Name, problem)` at its existing return sites from the problem text.
- `gateRecheckDueAt` reports whether `gateRecheckEvery` has passed from `last` to `now`, always true for a zero `last`; `Run.gateRecheckDue` keeps its signature and calls it with `run.clock.Now()`.

The new functions return only the package's own values, never a negative verdict, a verdict sentinel, an error or an `Errorf` (D3).
Every counted return and `allOutputFilesExist` call of `handleGatedBoundary` and `evaluateGate` stays at its site in `wait.go`, so `completionsignal_enforcement_test.go` passes unedited.
The extraction must not grow `wait.go`, a ratchet-listed file; lower its entry in `cmd/lym#fileLengthRatchet` to the length this card leaves, which the ratchet test requires once the file is shorter than its entry.

`internal/shuttleengine/gaterules_test.go` holds `TestGateRules`, a `tier0` table test whose rows build `gateBoundaryFacts` and `gateEntryFacts` values with their expected step, state or problem, including every contract problem and entry state the gate tests of `gate_terminal_test.go` and `gate_list_test.go` assert, the held-count reset and bound, and the recheck's zero, early and due cases.
It runs in under 0.1 seconds of one `tier0` run.

**ImpactSummary:** Three unexported `Run` methods in `wait.go` delegate their decisions to new pure functions in the same package; signatures unchanged, no caller outside `wait.go` affected, one ratchet entry lowered.
