```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions** (from the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- G-Package: split `TestRun_TeardownScenario` (pairteardown) and `TestBoardServeScenario` (boardcli) into the few broad tests their behaviours need, and move what needs no live rig to tier0.
- G-How-1: move the package's decisions into code that does no I/O, tested as table rows at tier0.
- G-How-2: keep few broad tests over one shared rig for what only a live rig shows.
- G-How-3: keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- G-How-4: measure before and after, two runs per tier, and give both in the change description.
- G-Measurement calls: the orch's grant for measurement runs. It is a permission, not something the diff must build.

**Changes → decisions:**
- C1 `internal/boardcli/serveopen.go`: `runServe` extracted, plus tier0 `TestRunServe_BesideARunningServerReportsItRunning` in `serveopts_test.go` → G-Package, G-How-1, G-How-3. This moves the serve-beside-a-running-server answer to tier0.
- C2 `internal/boardcli/serve_linux_integration_test.go`: renamed to `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`, serve step dropped, `NewHub` replaced by `CopyHub`, and a second-open address assertion added → G-Package, G-How-2, G-How-3. The new address assertion stands in for the reuse check that the dropped `Probe` used to make.
- C3 `internal/pairteardown/claim.go`: `finalizeDone` split out of `childLanded`, plus `TestClaimReads` in `claim_test.go` → G-Package, G-How-1, G-How-3. The claim reads move to tier0.
- C4 `internal/pairteardown/teardown_integration_test.go`: split into the refusal test and two removal tests, three board-claim steps dropped, the draft-claim assertion folded into the plain-removal step, and `liveHub`, `runSteps`, `requireUntouched` and `removeFile` added → G-Package, G-How-2, G-How-3.
- C5 `docs/research/README.md` and the `report.md` preamble outcome → forced by C1–C4. `PATTERN-research-preamble` requires that a change acting on a study update its preamble and index entry.
- C6 `_lym/landing/summary.md` measurement tables → G-How-4. Both packages carry two before and two after runs for every tier: pairteardown tiers 0–2 and boardcli tiers 0–1.

**Decisions → changes:**
- G-Package → C1, C2, C3, C4.
- G-How-1 → C1, C3. `settleClaim` was already free of I/O; the reads that do I/O are pinned at tier0 over temp files, and tier0 permits that.
- G-How-2 → C2, C4. There is a partial departure; see the finding below.
- G-How-3 → C1–C4.
- G-How-4 → C6.
- G-Measurement calls → nothing to build.

No change lacks a decision: nothing in the diff is unrequested scope.

**Findings:**

1. **LOW**, class `scope`, `internal/pairteardown/teardown_integration_test.go:178-190` (`liveHub`), called at lines 279, 368 and 411.
   - **Summary:** G-How-2 asks for "few broad tests over one shared rig". The split gives each of the three tier2 tests its own hub copy and tmux server, so the package now has three live rigs where the old scenario had one.
   - **Evidence:** the decision record's `## Goal` → How, bullet 2, against the diff's `liveHub` (lines 176-190 of the pairteardown piece, `004-internal-pairteardown.diff`), which each new test calls.
   - **Context:** the change description's "Design decisions" section argues for the choice: parallelism, and the last-session socket assertion. Within each test the steps do share one rig, and the refusal steps now share one pair. Whether "one shared rig" means one rig for the package or one per test is the parent's reading to settle. The fix is either to keep the three rigs and leave the ruling to the parent, or to fold the two removal tests into one test over one hub.

Tool calls: none. Throwaway repositories created: none.
