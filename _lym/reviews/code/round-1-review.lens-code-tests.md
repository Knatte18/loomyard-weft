```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked whether each behaviour the diff adds that matters has a test that would fail if it broke. I found one gap, filed LOW below, and no narrow tests that one broad test should hold.

**Behaviours and the tests that pin them**

1. **Preflight refuses a hub that declares tiers but no tier0.** Pinned at each layer:
   - the check itself: `TestConfig_TierUse/RequireTier0`, the exact-text row (`internal/gateslot/config_test.go` RequireTier0 subtest);
   - the wiring: `TestWire_DefaultConfig`'s subtest "Preflight is told the gate check, which refuses tiers without tier0" (`internal/loomcli/wiring_test.go:651-665`);
   - the stuck reason: the row `FailingGateCheckIsStuckWithTheGateReason` (`internal/preflightshed/preflight_test.go`).
2. **A zero-tier hub keeps starting runs.** The decision record requires this, and a break would refuse every fresh hub. Pinned by the RequireTier0 row "a hub that declares no tier passes" and the first half of the wiring subtest, which runs over `ConfigTemplate`. `Config.Gate`'s zero-tier rows do not reach `RequireTier0`, because `Gate` returns before calling it; those two tests are what pin this.
3. **The Preflight row passes `Env.PreflightGate` on to its producer** (`internal/shedrecipe/entries_simple.go:27`). No test pins this. Details are in the finding.
4. **The order of the checks: drift, then gate, then harden.** Drift over gate is pinned by `FailingDriftCheckWinsOverTheGateCheck`. Gate over harden has no row. That is not critical, so it is no finding.
5. **The reworded `lym gate test` refusal** names the set command and the route to the parent. Pinned by `TestPlanTierRuns`'s row "a hub with no tier0", which matches the text exactly (`internal/gatecli/tiers_test.go:587-593`). The integration row "a hub with no tier names lym config gate" now asserts more specific text than before (`test_integration_test.go:2237`).
6. **An absent `gate.yaml` passes Preflight.** No test. It is not critical, so it is no finding.
7. **`Config.Gate` still refuses a hub with tiers but no tier0.** The MeasureCall and TierList rows now match a shorter substring (`config_test.go` rows at diff lines 1044 and 1079). The exact text is still held by the new RequireTier0 row, and `Gate` returns `RequireTier0`'s error unchanged. Under the rubric, a check another test still holds is not loosened, so this is no finding.

**Narrow tests a broad test could hold:** none. The new preflightshed rows are rows in the existing `TestPreflight_StencilsCheck` table. The RequireTier0 subtest is a cheap table at the public surface of a new method, and the wiring subtest exercises the real config load.

**Findings**

- **LOW, consistency, `internal/shedrecipe/entries_simple_test.go:295-321`.** No test pins that `preflightEntry` passes `env.PreflightGate` into `preflightshed.Checks`. If `Gate: env.PreflightGate` were dropped from `entries_simple.go:27`, the run-start check would silently never run and every current test would still pass:
  - the wiring test calls `c.env.PreflightGate` directly;
  - the preflightshed tests build `Checks` themselves.

  The test already has one row per forwarded check ("Preflight forwards the stencils check" and "Preflight forwards the drift check"). The fix is a third row, "Preflight forwards the gate check", in that test, asserting the stuck reason `gate config check failed: ...`.

**Tool calls**

1. A grep of the `_test.go` files for the `Preflight*` Env fields. My context lacked which tests pin how those checks are passed on.
2. A read of `internal/shedrecipe/entries_simple_test.go:285-330`, to confirm the existing forwarding rows and their form.

I created no throwaway repositories.
