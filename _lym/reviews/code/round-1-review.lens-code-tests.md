```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **`Config.MeasureCall` returns `""` when the hub declares no tier.** This is the root cause the commit names. Pinned by the `TestConfig_TierUse/MeasureCall` row "a hub that declares no tier names no call, since no call runs a test there" (`internal/gateslot/config_test.go:1055`). If a call were rendered again, that row would fail.
2. **`DarnTable` builds a gated writer's table when `MeasureCall` is empty and renders the no-tier branch of item 3.** Before the fix the writer was told to make a run that ran nothing. Pinned by the new `TestDarnSpec` row "a hub with no test tier tells the gated writer no test run exists, and names no measuring call" (`internal/darnengine/spec_test.go:168-180`). It would fail if `DarnTable` refused again or if the wrong branch rendered.
3. **A hub with tiers still gets the measuring-call branch and none of the no-tier text.** Pinned by the existing gated `TestDarnSpec` row, which now also excludes `noTierStep` (`spec_test.go:157`). In `internal/loomcli/wiring_darn_test.go`, the rows at 354-362 also assert the rendered call end to end.
4. **The wiring path on a no-tier hub (`wireDarn` passing `MeasureCall`'s `""` into `DarnTable`).** No end-to-end test covers it: `wiring_darn_test.go` has no no-tier row. Each half is pinned by items 1 and 2, and the composition is one assignment, so no finding.
5. **The undeclared-key refusal still applies on a no-tier hub.** `Gate` decides it before the new early return. The row at `config_test.go:1056` uses a config with tiers, not a no-tier one. This is a single refusal case and not critical, so no finding.
6. **The dropped `TestDarnSpec_Refusals` row.** The behaviour it pinned, refusing an empty `MeasureCall`, was removed on purpose. The row's input now produces the valid prompt that item 2's row asserts. The `Loosened-Check:` trailer names that cause. No finding.

**Findings**

- **LOW, class `design`, `internal/darnengine/spec_test.go:86-90,168`: the new row asserts static stencil prose beyond what branch selection needs.** `noTierDescription` ("name each value or expectation no test run confirmed and the file it came from") sits in the same `{{- else}}` branch as `noTierStep`, so it adds no branch coverage and only pins the wording. The rubric's Test economy rule counts "a new assertion on the static prose of a stencil" as a finding. Evidence: `contracts/stencils/darn/darn-fragment-make-change-gated.md:54-58` and the `spec_test.go` diff hunk at line 43. Fix: drop `noTierDescription` and keep `noTierStep` as the one marker that the no-tier branch rendered.

No narrow tests were added that a broad test could hold: the new case is a row in the existing table-driven `TestDarnSpec`.

Tool calls: none.
Throwaway repositories created: none.
