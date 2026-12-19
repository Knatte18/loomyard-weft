```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the Goal points of the board entry and to the record's one `Added after Discussion` entry.

**Decisions (from the board entry's Goal and the record's added entry)**
- G1: move farmlive's tier 1 and tier 2 tests to a tier of their own. No run's gate and no finalize runs that tier. The deploy runs it before it sends a release, and refuses the release when it fails.
- G2: the tier also runs by hand with `lym gate test --tier <n>`.
- G3: a diff touching `internal/farmlive`, or the farm, release and peer code it tests, still runs the tier in that run's gate.
- L1 (Limits): no test is dropped or replaced by recorded behaviour.
- L2 (Limits): state the gate tier times before and after from `lym gate report`.
- A1 (Added after Discussion, parent): the run lands code only, and the hub orch applies the three gate.yaml changes after landing. After figures are measured later, outside the run.

**Per change: the decision it traces to**
- C1, `internal/farmlive/*_integration_linux_test.go`: `tiergate.Require` 1 and 2 changed to 5 (8 tests; the tier3 test stays). Traces to G1 and L1: no test is removed.
- C2, the `//lym:only upkeep` marker removed from `crashreport_integration_linux_test.go:20-24`, plus the matching exception in `pattern/PATTERN-test-speed.md:218-219`. Forced by C1. The marker would put a test of manual tier5 under an upkeep key that does not list tier5, and the template text at `internal/gateslot/template.yaml:509` says such a call is refused.
- C3, the `gate.tiers.<tier>.watch_paths` mechanism: `gateslot/tiers.go` (field, decode, malformed-pattern refusal, `WatchedChange`), `gateslot/keynames.go`, `gatecli/keynames.go`, `gatecore/watchpaths.go`, `gatecli/watchpaths.go`, and the hook in `gatecli/scope.go:344-348`. Traces to G3. It also carries G1's "no run's gate runs it" for a change the tier does not watch.
- C4, `gateslot.ReleaseGateKey` (`tiers.go:202-205`) and the release gate call before `writeRelease` (`tools/deploy/main.go:120-128`). Traces to G1's deploy part: a failed call means no release is signed.
- C5, docs and rule text: `docs/benchmarks/running-tests.md`, `pattern/PATTERN-test-speed.md` (tier table, key table, "`tier5` runs at release"), and the docs in `farmlive/doc.go`, `gatecli/doc.go`, `gateslot/doc.go`, `gateslot/template.yaml:498,506` and `tools/deploy/doc.go`. Forced by C1, C3 and C4, which make the old text stale; it also documents G2's hand run.
- C6, tests: `gatecore/watchpaths_test.go`, the two new rows in `gateslot/config_test.go:557-564`, and the reordered `TestConfig_Inert` rows with the `WatchedChange` assertion (`config_test.go:1012-1044`). Forced by C3.
- No gate.yaml change is in the diff, which matches A1.

**Per decision: the changes that build it**
- G1: C1 and C4. Finalize leaving tier5 out is hub config, which A1 defers.
- G2: C1 together with the deferred tier5 config. A `--tier 5` call needs no code change, and C5 documents it in `running-tests.md:40,68-69`.
- G3: C3. The patterns themselves are config, deferred by A1.
- L1: C1 and C2. Every test is kept, only its tier changes.
- L2: none in the diff. The before figures are in `_lym/landing/summary.md` ("To check by hand"), and A1 moves the after figures outside this run, so this is no scope gap.
- A1: honoured, since the diff carries no `gate.yaml`.

**Findings**
None. Every change traces to a decision or is forced by one that does. Every decision is built by a change, or deferred by the A1 entry.

**Tool calls**
None. My inherited context held the diff, the decision record, the board entry and the change description.
