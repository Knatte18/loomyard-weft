```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to a Goal point and each Goal point to the changes that build it.

**Goal points** (the decision record has no `Added after Discussion` entries):
- **G1 (#495a):** the landing gate runs the farm-skipped set on the hub machine before it passes.
- **G2 (#495b):** every farm-routed call's summary names the skip count on a line of its own.
- **G3 (#494a):** `--tier` accepts the `tierN` spelling beside the bare number.
- **G4 (#494b):** a call whose tier is carried says so plainly and names `--no-carry`.

**Changes → Goal point**
- **C1, farm-skip tally and closing line → G2.**
  - Covers: `farmSkipTally` and `printClosing` in closing.go, `farmSkipped` in tierrun.go, and the count in `runFarm` and `rerunAfterFarm` in farmroute.go.
  - Also: `runEnd.farmSkips`, `report` and both `printClosing` call sites in run.go, the farmdoc.go doc lines, and the `wantFarmSkips` rows in farmroute_integration_linux_test.go.
- **C2, `tierN` accepted by `--tier` → G3.**
  - Covers: `tierFlagValue.Set` and the help text in cli.go, and doc.go:181.
  - Forced by C2: the new `tierNumberRefusal` wording, the reworded cli_test.go refusal row, and the new `tier_name_reaching_the_tier` row.
- **C3, carried tier says so and names `--no-carry` → G4.**
  - Covers: `reusedLine` renamed to `carriedLine` in green.go, `reportCarried` in run.go printing the line even with no logs, and the doc.go carry paragraph.
  - Forced by C3: the `wantCarried` check in scopes_integration_test.go.
- **Without a Goal point:** none. Every hunk traces to G2, G3 or G4, or is forced by one of those changes.

**Goal point → Changes**
- **G1:** none in the diff. The change description says existing code already covers it: the moved-test rerun in `runSkippedHere`, or a whole-tier rerun on this machine.
- **G2:** C1.
- **G3:** C2.
- **G4:** C3.

**Findings**

1. MEDIUM · scope · `internal/gatecli/farmroute.go:476-495`
   - **Summary:** G1 gets no change, and the existing code it relies on lets a finalize (landing) gate pass while its farm-skipped tests run on no machine. This happens when the tier's skips are not movable (its counter kind cannot select tests, or its command takes no targets or `{args}`) and this machine keeps the run's row off.
   - **How it happens:**
     - The first attempt gets the cause "skipped N tests on the farm" from `farmRerunCause` (farmroute.go:666-667).
     - Because `len(e.keptOff) &gt; 0`, it goes to `rerunOnPeer` (farmroute.go:506-510).
     - The peer attempt runs with `after != nil`, which forces `cause = ""` (farmroute.go:476-484).
     - Since `movable` is false, `runSkippedHere` is skipped (farmroute.go:492), and the pass stands with the skips unrun anywhere.
   - **Not an upkeep exemption:** `upkeepOnFarm` exempts only the `upkeep` key (farmroute.go:262-264). The landing gate is `finalize` (gateslot/tiers.go:177).
   - **Summary claim is wrong:** `_lym/landing/summary.md`'s "Design decisions" says the landing gate needs no new step. It lists the ways skips end up running nowhere as upkeep, a failed attempt, and a moved run that could not start, and it leaves this one out.
   - **Fix:** under a non-upkeep gate, fail (or refuse to let stand) a pass whose farm skips ran nowhere. Or, if that is not possible for a row this machine keeps off by design, defer to the parent for a ruling and correct the summary's account.

No other scope findings: no change goes beyond the Goal, and G2–G4 are each built.

Tool calls:
1. `grep` for `keptOff` assignment in gatecli and the landing gate key name in gateslot/landingshed: my context did not show which gate key landing uses or where `keptOff` is set.
