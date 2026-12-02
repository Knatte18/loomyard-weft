```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the round-1 diff. I made no tool calls and created no throwaway repositories.

**Critical behaviours and the tests that pin them**

1. **`farm: false` decodes to `Tier.NoFarm`.** `TestLoadConfig` pins it in the row "a tier with slots all, covers and every key loads" (`internal/gateslot/config_test.go:325-335`).
   - That row sets `farm: false` on tier1 and expects `NoFarm: true`.
   - In the same row, tier0 has no `farm` key and expects the zero `NoFarm`, so the default "goes" is pinned too.
   - If decoding dropped the key, the operator's `farm: false` on tier1 would be silently ignored and the tier would go back to the farm.
2. **A `NoFarm` tier stays local when the host comes from the setting.** `TestFarmRoute` pins it in two rows, "a tier kept off the farm stays local" (placeOn `auto`) and "...stays local when the setting names the farm" (placeOn `farm`), at `internal/gatecli/farmroute_test.go:69-70`.
   - If `farmRoute` checked `e.placeOn` instead of `e.request.host`, the second row would fail.
   - Dropping the `NoFarm` clause would fail both rows.
3. **A `NoFarm` tier goes when the call's own `--host` is `farm`.** `TestFarmRoute` pins it in the row "...goes when the call's --host names the farm" (`farmroute_test.go:71`).
   - If the `--host` override were inverted or dropped, this row would fail.
4. **Existing farm-route conditions are unchanged.** The pre-existing `TestFarmRoute` rows still cover them; they only gained the empty `hostFlag` column (`farmroute_test.go:62-68`).

**Narrow-test check**

The diff adds no new test function. Every new case is a row in an existing table, either `TestFarmRoute` or `TestLoadConfig`'s every-key row.

The two "stays local" rows are not redundant. One varies the host setting between `auto` and `farm`, and only the `farm` row catches a mutant that reads the setting in place of the call's `--host`.

**Findings**

None.

**Tool calls**

None. Everything I needed was already in my context: both diff pieces, the start of `farmroute_test.go`, and `decodeTier`.
