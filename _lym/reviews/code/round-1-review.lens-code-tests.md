```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **A machine or local layer event carries no old or new value** (the data-exposure fix). Pinned by the `LocalLayerWithholdsValues` and `MachineLayerWithholdsValues` rows of `TestConfigChangeDraftsWithholdUntrackedLayerValues` (`internal/hubevents/configchange_test.go:22-23`).
   - Both rows compare the whole `Draft` against a literal.
   - On the old code, `configchange.go` (diff lines 36-37) produced `slack.token old-secret → new-secret in the local layer`, so both rows fail before the fix.
2. **An unreadable machine or local layer file records no parse error**, since a YAML error may quote a value. Pinned by the `LocalLayerUnreadableWithholdsParseError` row (`configchange_test.go:24`).
   - Its exact `What` literal fails on the old code, which appended `: &lt;err&gt;`.
   - There is no machine-layer unreadable row. That is a single branch case of the same `untracked` check, so it is no finding.
3. **A tracked layer event keeps its old and new value**, so the fix does not over-withhold. Pinned by the `WorktreeLayerShowsValues` row (`configchange_test.go:21`).
   - The prefix check in `internal/loomcli/hubevents_integration_test.go:114` covers only the key, not the values, so the new row is not redundant.
4. **Each writer passes the right layer for machine and local files.** No test pins this, but the diff does not change it.
   - The writers are `configcli` at `configcli.go:345,364,398,419` and `hubreconcile` at `events.go:57`.
   - A mislabelled layer would bypass the fix. This caller code sits outside the diff, so it is no finding under this lens.

**Findings**

None.
- The diff adds one table-driven test at tier 0, with expected values taken from literals, so it is neither tautological nor a set of narrow tests.
- It loosens no check.

**Tool calls**

1. A grep across `_test.go` files for existing assertions on config-change event wording. My context did not show which tests read `KindConfigChange` text.
2. A read of `internal/loomcli/hubevents_integration_test.go:55-130`, to check whether that existing test already pins the tracked-layer value wording.

I created no throwaway repositories.
