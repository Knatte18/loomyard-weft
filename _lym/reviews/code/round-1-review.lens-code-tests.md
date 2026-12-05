```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow tests that a broad one could hold.

**Critical behaviours and the tests that pin them**

1. **Old `severe` state key moves into `KnockOff` on read, and a rewrite drops it** (a break loses the dobby's per-run post memory, so posts and chases repeat). Pinned by `TestState_RoundTripKeepsUnknownKeys`, new subtest "a knock-off memory an earlier build recorded under severe…" (`internal/dobbyengine/state_test.go:52-77`).
   - `ReadState` adoption: the post under `KnockOff.Posts` is checked against the literal `Build/1`.
   - `UpdateState` adoption: the file still holds `severe` when `UpdateState` reads it. Without the adoption, the empty `KnockOff` and the non-empty legacy field would write back as `severe` with no `knock_off`, and the `strings.Contains` check at line 74 would fail.
   - Covered.
2. **A hub event line of kind `severe-post` decodes as `knock-off`** (a break drops old knock-offs from `Important` and from the digest's halted list). Pinned by the assertion added to `TestEventJSONKeepsUnknownKeys` (`internal/hubevents/hubevents_test.go:357-361`). It expects the literal `"knock-off"`, not a constant. Covered.
3. **The dobby's post opens with the prefix the relay mentions the operator on.** Pinned by the `strings.HasPrefix(line, slackengine.KnockOffPrefix)` check in `TestKnockOffs_OperatorVerdictIsPosted`, plus the full literal post strings in `TestKnockOffs_StallChase`, `_ArbiterStall`, `_UnsettledHalt` and `stallPost` (`knockoff_test.go`), and `wantHead` in `runstall_test.go:430`. Covered.
4. **The relay mentions the operator on `[operator] knock-off &lt;slug&gt; [&lt;key&gt;]:` and dedups by slug and key.** Pinned by `TestOutboundRead_KnockOffPostMentionsTheOperator` (`knockoffmention_test.go`), using literal bodies. Covered.
5. **Creel's slug reader takes the new phrase.** Pinned by `TestOpeningSlug` rows `KnockOff` and `KnockOffUnkeyed` (`slackpost_test.go:19-20`). The `HalfPhrase` row moved to `merge` and still pins a half of a multi-word phrase. Covered.
6. **The digest reads a `knock-off` post as an operator wait.** Pinned by `TestComputeDigest`, `wantAlpha.Waiting` with `Wait: "knock-off"` (`digest_test.go:55`). Covered.
7. **The settlement table row's verdicts are unchanged after the `ActionKnockOff` rename.** Pinned by the `TestDecide_ActionRows` row at `stopclass_test.go:148`. The profile-or-project row text is the only rendered-text change, and `TestOverviewAutonomyTable_MatchesTheRenderer` holds the overview against the renderer. That is static prose, so it is exempt anyway. Covered.

**Two fix commits (75c707ac3, 959899c39):** their net effect against the base is the rename alone. Each expected string equals its base form with `severe halt` replaced by `knock-off`, and the spacing is unchanged. No assertion was loosened.

**Narrow tests:** none added. The state case is a subtest of the existing broad round-trip test, and the event case is an assertion inside the existing JSON test.

**Findings:** none.

**Tool calls:** none made; my context already held every test and diff I needed.
**Throwaway repositories:** none created.
