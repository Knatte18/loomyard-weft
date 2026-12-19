```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it.

**Decisions (goal points of the board entry, plus the Added after Discussion entries)**
- **G1:** fold the tests that build a hub, pair, repository or worktree per test or subtest into a few ordered flows that build each once.
  - Built by C1 and C2.
  - These two are the only tests that build such fixtures: the other tests are tier0, use fakes and start 0 processes per the gate's tier0 cost.
- **G2:** reuse one fixture across steps only where a step resets only the state it asserts on, and a failed step ends its flow.
  - The "failed step ends the flow" half is built by C1 and C2.
  - The reuse half is broken in C1: see F1.
- **G3:** keep every rule the deleted tests checked. Built by C1 and C2, except the one rule in F1.
- **G4:** change no production code. Built: the diff touches only two `_test.go` files.
- **G5:** if a fold sheds little, say so. Does not apply: the change description shows 870 → 445.
- **Measure:** processes, git calls and top-level tests, before and after, in the change description. Built there, not in the diff: 870/870/15 → 445/445/15.
- **A1** (Added after Discussion: before from the farm baseline, after from one farm call). Built.
  - Before is the tier2 baseline on septim, 870.
  - After is the tier2 call "tiers 2 targets" on septim, 445.
  - tier2's `LYM_TEST_TIER` is `0-2`, so that call ran the changed tier1 tests.

**Changes**
- **C1** — `sweep_integration_test.go`: one `newSweepFixture`, three ordered steps, `return` on a failed step, the doc comments, and the file-state check moved from `t.Errorf` to `t.Fatalf`.
  - Traces to G1, G2 and G3.
  - The `Errorf` → `Fatalf` change is forced by G2's failed-step-ends-the-flow rule.
  - The forget step no longer runs its own rename; the flow's rename step now does that, which follows from G1.
- **C2** — `start_integration_test.go`: the hub and pair built once, the rows reordered so the failed hand-off runs first, `return` on a failed row, and the doc comment.
  - Traces to G1 and G2.
  - The reorder is forced by sharing the hub. It holds up: with a missing lym path, row 1 runs no lym in the hub, and `Arm` and `Spawn` both fail to exec (`internal/kwinplace/child.go:67,107`). So the hub is untouched when row 2 runs.
- **No change traces to no decision.**

**Findings**

- **F1 — MEDIUM, class `scope`** (G2 and G3 partly unbuilt). Location: `internal/machinecli/sweep_integration_test.go:117-174`.
  - **Summary:** the refused-collision step pulls hub a's board from origin. The rename step's check that the rename sweeps `o-old`, a beam only origin held before the verb ran, therefore no longer starts from an origin-only `o-old`. The step reuses a fixture the step before changed, in state it asserts on.
  - **Evidence:**
    - `checkHub` calls `d.pull(boardDir)` before it judges a collision (`internal/machinecli/set.go`, the `skip, detail, err := d.pull(boardDir)` line in `checkHub`).
    - `pullBoard` runs `fabricengine.NewBolt(boardDir).Pull` (`internal/machinecli/cli.go:203-206`).
    - Hub a comes first in `hubsToSweep` (`internal/machinecli/hubs.go:85-99`), so the refusal pulls hub a's board before it refuses.
    - The fixture seeds `o-old` only through the second clone, to origin (`sweep_integration_test.go:86-89`). The rename step asserts `"o-old": "osl46"` (`sweep_integration_test.go:144`).
    - The change description says the refusal "writes nothing, so the rename starts from the same state it started from before". That is false: the pull rewrote hub a's local board.
  - **Fix:** restore the precondition. For example, have the second clone push a fresh beam under `osl-1046` to origin only, right before the rename step (keep the second clone in `sweepFixture`), and assert the rename sweeps it. Then correct the change description's claim.

Tool calls: none. My inherited context already held everything this lens needed.
