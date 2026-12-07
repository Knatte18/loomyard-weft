```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record's board entry.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries. The goal points are the Work bullets in `_lym/discussion/decision-record.md:11-19`:
- **W1**: find per-test time with and without `--gate`, and name the upkeep-only share.
- **W2**: cut the rest. It names three ways: move decisions still driven through live hubs or a local live farm into `gatecore`/`farmcore` tier0 rows; share rigs and built binaries across tests; keep only a few broad tests.
- **W3**: no remote farm; every call runs with `--host local`, and the tests' own local farms stay.
- **W4**: measure tiers 1 and 2 on the final commit, two runs before and two after, back to back, and give both in the change description.

**Per change:**
- **C1**: splits `TestFarmFlowsOnOneLiveFarm` into `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm`, each with its own farm (`farmrun_integration_linux_test.go:1-8, 658-716`). It also updates the headers of `farmattempt_integration_linux_test.go:4` and `farmroute_integration_linux_test.go:3`, which the split forces. Traces to W2's "cut the rest". It works against W2's "share rigs" by adding a hub, listener and farm.
- **C2**: makes `treeBound` serve asks in order and log waits for units (`heavytree_test.go:26-27, 32-40, 75-87`). Traces to W2. The wait log also serves W1.
- **C3**: reweights the bound: 12 units, with light, gate and farm weights. It moves the listen, pair, start-script and detach tests to `lightTreeUnits` (`heavytree_test.go:14-24`; `farm_integration_linux_test.go:227`; `pair_integration_linux_test.go:91-95, 507-508`; `detachfront_integration_test.go:772-773`). Traces to W2.
- **C4**: makes the flow rigs hold their units for the whole flow, and removes the per-step hold from `TestGateRunner` (`scopes_integration_test.go:101-102`; `test_integration_test.go:706-707, 1754-1756, 1771-1774`; `detachfront_integration_test.go:313-314`). Traces to W2.
- **C5**: updates the outcome in the study's preamble and in its index entry (`docs/research/README.md:455`; `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:9-12`). Forced by C1–C4 under PATTERN-research-preamble.

**Per decision:**
- **W1**: no diff change; the change description answers it (`summary.md:11-31`, a profile table plus the four upkeep-only tests). It gives only the longest test per call, not time per test. That point is borderline and not raised.
- **W2**: built by C1–C4 for the "cut" part. The tier0 move into `gatecore`/`farmcore` and the sharing of rigs and built binaries are not built by any change (finding 1).
- **W3**: met. The measuring command carries `--host local` (`summary.md:55`), and the tests' farms stay local.
- **W4**: measured in `summary.md:55-79`. The after side ran on `69860393c`, not the final commit `a58bb8c41`; finding 2.

**Findings**

1. **MEDIUM, scope.** Location: `internal/gatecli` (the diff overall), and `_lym/landing/summary.md:33-50, 91-106`.
   - Summary: W2 asks to move decisions still driven through live hubs or a local live farm into `gatecore`/`farmcore` tier0 rows, and to share rigs and built binaries. No change in the diff does either, and the record licenses neither omission.
   - The diff touches only `docs/research` and `internal/gatecli` test files; no piece touches `internal/gatecore` or `internal/farmcore` (diff pieces 001–003).
   - C1 goes the other way on rigs: one shared farm rig becomes two, at `farmrun_integration_linux_test.go:664-716`.
   - Neither "Design decisions" nor "To check by hand" says why the tier0 move was left out. The second names only "fewer unit-seconds or a bound sized from the peak memory" as next steps.
   - The record has no `Added after Discussion` entry and no `## Rulings` (`decision-record.md:22-33`).
   - Both tier targets are still missed (`summary.md:8`), so the "cut the rest" this item asks for is not done.

2. **NIT, scope.** Location: `_lym/landing/summary.md:57`.
   - Summary: W4 asks to measure "on the final commit", but the after side ran on `69860393c`, the last test commit, and not on HEAD `a58bb8c41`.
   - The only commit after it touches docs alone (`git log`: `a58bb8c41`, "Record the gatecli follow-up…"), so the figures still hold for the code. The departure is unstated beyond the words "last test commit".

Tool calls: none. Throwaway repositories created: none.
