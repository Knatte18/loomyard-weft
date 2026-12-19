```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: checking the record's bounds, guarantees and claims about existing code against counterexamples.

**Findings**

1. **BLOCKING, D2 (rule home) and the PATTERN changes section:** moving the farm fallback outcome into `internal/gatecore/` breaks `PATTERN-leaf-packages`, and the record does not say so.
   - The background's `internal/gatecore` section says the package holds `lym gate test`'s decisions "outside the farm as functions from plain facts".
   - D2 moves the farm fallback outcome (placement machine and cause, record outcome, rerun cause, tool-skip, budget rerun) into `gatecore`. D2's import bound holds, but the move still breaks the entry's scope.
   - The record names no entry change and has no `## PATTERN changes` section.
   - Fix, either of:
     - Keep a leftover farm decision as an unexported pure function in `internal/gatecli`, beside `farmRerunCause` and `choosePeerFarm`, with a `tier0` table there.
     - Or declare a `changes` bullet for `PATTERN-leaf-packages`.

2. **MEDIUM, Constraints (the `PATTERN-test-speed` bullet) and D2:** the claim "no package's test count or cost baseline is raised, since the cut lowers both" is broken for `internal/gatecore`.
   - D2 says a moved rule gets "one `tier0` table test" in `gatecore`. That is a new top-level test in a package whose tests the cut does not reduce.
   - So the count rises past the merge base's, and the tier run fails with a test-count finding unless `lym gate baseline raise internal/gatecore --reason …` is run and the change description names the test.
   - Fix: make each moved rule a row of an existing `gatecore` table, or state the raise in D2 and its acceptance criterion.

3. **MEDIUM, D3 (`strandrig_test.go` removal):** the reason given for deleting the one test confuses two rigs.
   - `newStrandRig` is production code in `internal/gatecli/cardfixer.go`, which builds the reed and pause geometry for a card fixer. It is not the test rig D3 creates.
   - "Every flow over the rig proves it wired" refers to the new `rig_test.go` helpers, which never call `newStrandRig`.
   - Other test files reference it: `farmchoice_test.go`, `farmpeerlink_integration_linux_test.go` and `pair_integration_linux_test.go`. Whether one of them asserts the wiring `TestNewStrandRig_RunnerIsWired` pins is unverified.
   - Fix: let D5's covered-by rule judge this test like any other, and drop the blanket reason.

4. **LOW, D5 (wording deletion against the kept SSH-user refusal):** the kept refusal is asserted only through a wording pin.
   - `TestFarmPair`, in `pair_integration_linux_test.go`, asserts the refusal by matching the substring `logs in as \"root\", and the farm's server runs as the farm user lymfarm, never as root`.
   - That is the only assertion holding the rule `PATTERN-gate-farm` names, and D5 deletes static-wording pins.
   - A cutter following D5 literally could reduce it to "a refusal happened" or drop it.
   - Fix: D5's Kept bullet should name `TestFarmPair` and say the refusal stays asserted on the Go-filled user and the refusal itself.

5. **LOW, D4 (`//lym:only` bound):** the bound guards only one direction.
   - It forbids moving an unmarked step into a `finalize`-marked test.
   - It does not forbid moving a step of a marked live-farm test into an unmarked flow, which would bring live-farm cost into the task gates. That is the cost `PATTERN-test-speed` keeps out of them.
   - Example: the fallback rows that also run inside `TestFarmLeaseFlowsOnOneLiveFarm` (marked `finalize`) next to the unmarked `TestFallbacksOverAScriptedFarm`.
   - Fix: state the bound both ways, so a step keeps exactly its test's marker keys.

**Claims attacked**

| Claim | Result |
|---|---|
| D2 bound: `gatecore` gains no `gatecli`, farm or `lymnet` import (it imports only stdlib in production) | Holds, but see finding 1 |
| D2 bound: no `lymnet/` file changes | Holds |
| D1: `reportengine` is pure over its seam and all `tier0` | Holds; `TestExtractLanded`'s `os.Mkdir` is a `tier0` temp-dir fixture |
| D3: `strandrig_test.go`'s test is covered by the flows | Broken (finding 3) |
| D4: `//lym:only` bound keeps checks in the task gates | Partly broken (finding 5) |
| D5: SSH-user refusal stays held | Holds through `TestFarmPair`, but fragile (finding 4) |
| D6: `internal/gatecli` holds a `tier2` test in `scope_test.go` | Holds (`tiergate.Require(t, 2)` is present) |
| D7: a `tier1` call without `--gate` runs the `finalize`-only tests and measures the whole package | Holds, per `PATTERN-test-speed` |
| D7: `reportengine` holds no `tier1` test | Holds |
| Constraints: no test count raised | Broken for `gatecore` (finding 2) |
| Constraints: `PATTERN-network-module` | Holds |
| Open risk: `farm-keep-runs-on-septim` touches `farmchoice.go` | Holds |

**Tool calls**

- Grepped `gatecore`'s imports, the `PATTERN-leaf-packages` index, `newStrandRig` users and SSH-user refusal sites. My context had no import list, no leaf background and no reference sites.
- Read the `internal/gatecore` section of `PATTERN-leaf-packages.md`, `newStrandRig`'s definition and the refusal assertion in `pair_integration_linux_test.go`, to confirm the three findings above. My context had only file names for these.
