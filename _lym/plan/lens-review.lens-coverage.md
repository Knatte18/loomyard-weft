```yaml
lens: coverage
outcome: reported
```

Coverage lens: findings on the plan against the decision record. Only gaps are reported.

1. **MEDIUM — Shared Decisions / D1 and the arbiter's "One landing change" entry.** The plan bumps to tenter v0.15.0, but the record names a different release.
   - The added entry says go.mod moves to "the first tenter release after v0.13.0 that carries D1's fixture changes … and D11's size key". That release is v0.14.0 (tenter `e745896`, `a8806e1`).
   - The overview's first Shared Decision picks v0.15.0 on its own judgment, and no `Added after Discussion` entry records that choice.
   - The reasoning holds against the code:
     - v0.14.0's fixture sets `local_tcp: deny`.
     - `internal/tenting/agentpolicy_test.go:46` pins `allow`.
     - v0.16.0 raises `session_bytes`, which D9 rules out.
   - Even so, the departure from the answer key is a parent decision.
   - Fix: ask the parent to record v0.15.0 before the plan relies on it.

2. **MEDIUM — D6 npmrc probe (card 6).** The card refuses on a different condition than the record names.
   - D6 says the check start "refuses the start while one exists, naming the file". Its Bound says an `npmrc` under any Node install "refuses every hub's tented starts on that machine".
   - Card 6 refuses only when the probe finds the file readable inside the tent, and states the Bound "a file the tent cannot read refuses nothing".
   - That condition is narrower than the record's. The grant on `node-versions` is `[exec]` (`fnm-node` in the v0.15.0 fixture), so whether the tent can read the file depends on how tenter enforces exec-only grants. No planned test shows the refusal fires under the real policy.
   - Fix: refuse when `NodeConfigFiles` finds a file, as the record says.
   - Alternative: ask the parent to record the narrower condition, and have `TestAgentPolicy_*` (tier1, shipped policy) show such a file is readable under the shipped grants.

3. **MEDIUM — D4 acceptance criterion: "pins the `${agent_cache}` value, built from the row's hub" (card 2, `TestForAgent` row `FillsAndCreatesTheHubsAgentCache`).** The row cannot tell which path the value was built from.
   - Its want is read back from what the start created (`agentCacheOf`, "the one directory the walk finds"). It asserts only that the value lies directly under `<home>/.cache/lym-agent` and that it differs between two hubs.
   - Two cases would still pass:
     - A hash of `boltDir`, the worktree, or any other per-hub path, in place of the hub directory `filepath.Dir(boltDir)` the Shared Decision names.
     - A hash that differs from Codex's, if both call sites were not one function.
   - The test-economy rule says expected values come from a literal or the spec, never from the code under test.
   - Fix: build the want from `lymdirs`' root joined with `standalonestate.Hash8(hub)`, using the test's own hub path. At minimum, assert `filepath.Base(value)` equals `Hash8(hub)`.

4. **LOW — D4 Codex (card 7, `TestPrepare_ExpandsHomeInWritableRoots`).** The expected root comes from the function under test.
   - The card creates "`tenting.AgentCacheDir` of that Bolt directory under the test's home" and wants that same value in the roots.
   - That holds by construction: if `AgentCacheDir` and the cache's creation disagreed, the test would still pass.
   - Fix: build the want from the literal `<home>/.cache/lym-agent/<Hash8(hub)>`.

5. **LOW — D4 "only while the hub's tenting is on" (card 7).** Card 7 gates the root on `Spec.Confined`, which is a narrower condition than the record's.
   - `Spec.Confined` is false when tenting is on but the spec keeps the launch outside tenter (`specConfined`, `internal/shuttleengine/tenter.go:627`).
   - Such a launch gets no tent settings, so leaving the root out is defensible. The card should still say so, so the change of condition is recorded.

6. **LOW — D4 link refusal at the setting level (card 4).** No row covers a linked tent-setting directory.
   - The record refuses a start "whose value is a link, lies beneath a link below that root".
   - Card 2's `AnAgentCacheThatIsALinkIsRefused` covers only the per-hub directory as a link.
   - The parse refusal (card 1, `..`) covers a value outside the cache only at the table level.
   - No row has a session replace `{agent_cache}/go-build` with a link and then start again, though that is the planting path D4's Bound names.
   - Test economy admits it only as guarding something critical, which this arguably is. Fix: add one row in `TestForAgent` (card 4) with `gate: go` and `go-build` linked.

7. **LOW — D5 operand (card 4, `tentSettings`).** The settings may come from a different row than the session settings.
   - `tentSettings` reads the row through `gateslot.LoadConfig(configengine.Dirs{Board: boltDir})`.
   - The record's session settings come through `fabricengine.ConfigDirs(l)` (`hubgeom.sessionEnv`, `internal/hubgeom/hubgeom.go`), which includes the machine and worktree layers.
   - If `gate.scoper` is set in a layer other than the Bolt default layer, the tent settings and the session settings would follow different rows.
   - Fix: state that `gate.scoper` lives only in the hub default layer, or load with the same dirs.

8. **LOW — D5 criterion "an untented session carries no tent setting's value, and a TypeScript one keeps its session setting" (card 4).** The cited row reaches neither branch.
   - Card 4 relies on `SwitchOffStartsOutsideAnInstalledTenter` unchanged. That row runs with no Bolt checkout and no language row (`fastConfig`), and its line is `fixed("launch-cmd")` (`internal/shuttleengine/tenter_test.go:185`).
   - So it holds no TypeScript row and no tent setting, and would still pass if an untented path applied tent settings.
   - The record names this row, so this is not BLOCKING. A row with `inHub`, a TypeScript gate config and the switch off would reach the branch.

No finding on D3, D7, D8, D9, D11 or D12: they are review criteria and the cards carry them. D10 and D13 have their rows on card 3 and card 2. The regex in finding-free card 3 matches tenter v0.15.0's real line (`cli/command.go:573`), which does carry the `; way forward` tail.

Tool calls:
- `lym stencil list` plus a `git grep` of tenter v0.15.0 for "a layer is missing": the output of `lym stencil list` was too large to read. The grep showed tenter's real required-layer line, to judge card 3's regex. My context did not have the line's text at v0.15.0.
- Re-ran that `git grep`, plus `sed` of `internal/shuttleengine/accountrelaunch_test.go:548-575`: the first call's output was lost to truncation. The `accountrelaunch_test.go` read checked whether that test stages a policy that a tented start resolves, which my context did not show.
