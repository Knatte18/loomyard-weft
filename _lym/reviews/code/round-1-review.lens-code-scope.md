```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Goal points** (board entry `## Goal`; the record has no `Added after Discussion` entries):
- **G1**: the farm sends every program a tier's tests need, `uv` and `node` included, whatever the hub's language, so a Go hub's tier finds them on septim without a hand install.
- **G2**: a farm run that skipped tests for a missing program or a missing host capability, such as a Landlock ABI, reruns only those tests locally, never the whole tier.
- **G3**: the gate's answer names the tests it moved.

**Changes in the diff → goal point**
- C1 `docs/gate-farm.md:253-256`, the paragraph saying `uv` and `node` travel with the `python` and `typescript` entries of `gate.farm.toolchains`: traces to G1, but changes no code or config.
- C2 `missingCapabilitySkip` (`counters.go:127`), its use in `observeTest` (`counters.go:177`), and the new Landlock and user-bus rows in `counters_test.go:224-240`: traces to G2's capability half.
- C3 `counterKind.selectTests` (`counterkinds.go:41,103`), `skippedTestsRun`, `runSkippedHere`, the `movable` wiring in `runFarm` (`farmroute.go:72-88`), `farmRerunCause`'s `toolSkipsStand`, `tierResult.toolSkipsHere` (`tierrun.go:87`) and the host choice in `report` (`run.go:818-822`): trace to G2's "rerun only those tests locally".
- C4 the move line in `runSkippedHere` (`farmroute.go:310-313`), which names every moved test on stderr and in the log: traces to G3.
- C5 the new wording of `describeToolSkips` and `toolSkipLine` (`farmroute.go:262-268,344`) and the edited assertions in `farmroute_test.go:240,291`: forced by C2, since a tool skip can now be a capability.
- C6 `doc.go:530`, where a local pass with a capability skip is no longer carried: forced by C2, because the local path reads the same `ToolSkips`. The change description states it, and it matches issue #420's "same green" problem.
- C7 doc-comment updates in `farmdoc.go:207-254`, `farmroute.go:361-368,518-519`, `run.go:327,779`, `junitcounter.go:162` and `counters.go:78,114-141,242,423-431`: forced by C2 and C3.
- C8 `observingExecutor.runs`, `fallbackCase.takesArgs`, `wantLocalRun`, `invocationArgs` and the new row of `fallbackCases` (`farmroute_integration_linux_test.go:103-500`): forced by C3, as its test.

No change goes beyond scope. Every hunk traces to G1–G3 or is forced by a change that does. No `Pattern-Departure:` trailer appears in the range.

**Goal point → changes**
- G1: C1 only, which is documentation. No code or config change builds it (see finding 1).
- G2: C2, C3, C5, C6 and C7. It is only partly built, since some tiers still rerun whole (see finding 2).
- G3: C4. The stdout JSON envelope carries only `ToolSkipped` (`run.go:691`) and no moved-test list. The stderr line is what the caller of `lym gate test` sees, so G3 counts as built.

**Findings**

1. **MEDIUM · scope · `docs/gate-farm.md:253-256`** — G1 is not built: nothing in the diff makes the farm send `uv` or `node` to a Go hub.
   - The diff only documents that an operator can add `python` and `typescript` to `gate.farm.toolchains`. That key's shipped default is still `toolchains: []` (`internal/gateslot/template.yaml:88`).
   - `_lym/landing/summary.md` (Design decisions, first bullet) admits this hub lists only `dotnet` and that setting the key is "a hub config change outside this diff".
   - So after merge, a Go hub's tier still finds no `uv` or `node` on septim without a hand install or a manual config change. The entry asks for this "whatever the hub's language".
   - Fix: make the farm send the programs the tier's tests need without per-hub config, or record the narrowing as the parent's call. Because the needed hub config change lies outside the fixer's write surface, defer it to the run's parent, who sets `gate.farm.toolchains` for this hub or rules the documented route enough.

2. **LOW · scope · `internal/gatecli/farmroute.go:275-279` (`skippedTestsRun`) with `farmroute.go:78`** — G2 says "never the whole tier", but a go-json tier whose command holds no `{args}` or no `{targets}` still reruns whole.
   - `skippedTestsRun` reports false in those cases, so `farmRerunCause` returns a cause and `rerunAfterFarm` reruns the whole tier (`farmroute.go:98-102`).
   - The change description lists this as kept behaviour ("still rerun whole, as before"), but it does not name it as a recorded narrowing, and the record carries no ruling or added entry for it.
   - Non-go-json counters do not reach this path: `ToolSkips` returns nil for them (`junitcounter.go:162`).
   - Fix: for an unselectable tier, let the pass stand with its skips named and not carried, which is the existing upkeep behaviour, instead of rerunning whole. Or have the parent record that the whole-tier fallback is accepted.

Tool calls:
- I listed the tracked gate config files and grepped their `toolchains` and command lines, to learn whether this hub's `gate.farm.toolchains` is in the repo and so whether G1 could have been built by the diff; my context held only the summary's claim.
- I grepped for `ToolSkipped` and `toolSkipped` in gatecli and gateslot, to learn whether the gate's JSON answer carries the moved tests for G3; my context did not show the stdout envelope's fields.

I created no throwaway repository.
