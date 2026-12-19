```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then checked each acceptance criterion and constraint against the decisions it touches.

**Findings**

1. **BLOCKING** (D2 against Constraints and D1's acceptance criterion): D2's new `gatecore` table tests raise `gatecore`'s test count, but the Constraints say no package's test count or cost baseline is raised.
   - D2 makes each moved rule "one `tier0` table test" in `internal/gatecore/`. Each is a new top-level test function in a package this cut never lowers.
   - `PATTERN-test-speed` ("A package holds to its test count") fails a package that goes past its merge-base count unless `lym gate baseline raise` states why. The rise also drops that package's cost baselines.
   - So D2's path either fails the gate, which D1's criterion "every gate passes" rules out, or needs a raise the Constraints say no package takes.
   - Fix: D2 names a `lym gate baseline raise internal/gatecore --reason …` for each new test, and the change description names the tests. Alternatively, the moved rules become rows of existing `gatecore` tables wherever one fits, and the Constraint is narrowed to the two cut packages.

2. **MEDIUM** (D2's peer stay-here family against D5 and D2's own bound): the rows "over `choosePeerFarm`" are not pure, and they re-check `farmcore`.
   - `choosePeerFarm` (`internal/gatecli/farmpeer.go`) calls `resolvePeer`. That reads the machine's peer record (`netstate.PeerDirs`, `peerengine.ReadRecord`) and then hands the decision to `farmcore.ChoosePeer`.
   - A `tier0` row over it reads machine-wide state from disk, so D2's premise that `choosePeerFarm` is pure is false.
   - The stay-here reasons (not approved, no approval, an SSH destination that matches 0 or 2 entries) are `farmcore.ChoosePeer`'s own answer. D5 deletes an assertion that re-checks a lower package's answer, so those rows are D5 deletions, not D2 rows.
   - A case `TestChoosePeer` lacks cannot gain a row there, because D2's bound changes no file under `lymnet/`. Yet that bound sends "a farm rule farmcore lacks a row for" to `gatecore`. That would copy a rule `farmcore` already holds into `gatecore`, giving it a second home.
   - Fix: the stay-here subtests go under D5 where `TestChoosePeer` covers them. The `gatecli`-level reason "gate.farm.enabled is false" stays a step of the peer flow. D2's bound says a missing `farmcore` row becomes a board note, never a copy of the rule.

3. **LOW** (D4's folds against D5's kept SSH-user refusal and its acceptance criterion): D5 keeps "the `gatecli` test of the SSH-user refusal" but never names that test.
   - D4 folds `internal/gatecli/farmchoice_test.go` and `internal/gatecli/farm_test.go` into tables, and D3 moves the farm helpers. Either can fold or rename the test that holds the refusal.
   - The D5 criterion ("remain and pass") then has no name to check against.
   - Fix: name the test, or say the refusal stays as a row of a named kept table.

**Pairs checked**

- D1 and D3 (`reportengine` production untouched, rig in `fake_test.go`): held.
- D1 and D2 (`gatecli` fewer tests, `gatecore` gains tests): broken, finding 1.
- D2 and D4 (`TestFallbacksOverAScriptedFarm` rows move, one scripted flow kept): held.
- D2 and D5 (rows for re-proved `gatecore` steps, deletion of lower-package re-checks): held for `gatecore`, broken for the `farmcore` peer family (finding 2).
- D2's bound and D2's peer family (`lymnet` untouched against missing `farmcore` rows): broken, finding 2.
- D3 and D4 (shared rig in a file all platforms build, farm rig Linux-only; helpers leave `internal/gatecli/farm_integration_linux_test.go` while `TestFarmListenAuthenticatesTheFarm` stays there): held.
- D3 and D5 (`strandrig_test.go` goes, rig proved by the flows): held.
- D4 and D5 (`//lym:only` keys kept; unmarked steps never move into marked tests; the peer-link and own-user merge, both `finalize`): held.
- D4 and D5 on the SSH-user refusal: weak, finding 3.
- D4 and D7 (merged flows and the "processes after not above before" criterion): held; the `gatecore` additions are `tier0` and start no process.
- D6 and D4/D5 (redundancy tags `tier0,tier1` plus `tier2`; the many `lymbin` tests land in "no coverage" and are judged by hand): held.
- D6 and D7 (redundancy run against the order of the before-measure): held; D7 only needs its call before the first change.
- D7 and D1 (`reportengine` has no `tier1` figures, stated as none): held.
- D8 and D3/D5 (names of removed tests, helpers and fixtures updated): held.
- Open risk and D4 (`farm-keep-runs-on-septim` edits `farmchoice.go` and adds tests while D4 folds `farmchoice_test.go`): raised to the parent, held.
- Constraints `PATTERN-network-module` and `PATTERN-test-only-code` against D2: held.
- Constraint on test count and baselines against D2: broken, finding 1.

**Tool calls**

- Read `choosePeerFarm` and `resolvePeer` in `internal/gatecli/farmpeer.go`, and the `stayWithNoFarm` subtests in `internal/gatecli/farmpeerlink_integration_linux_test.go`. My context held only the subagent's claim that these functions are pure, not their bodies.
