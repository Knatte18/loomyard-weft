---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/machinecli/sweep_integration_test.go#newSweepFixture
    summary: The refused collision step pulls hub a's board from origin, so o-old is already on hub a's local board when the rename runs; the rename step's o-old assertion no longer checks that a rename sweeps a beam that only origin held before the verb ran, a rule the base test pinned with a fresh fixture.
    fix: "In internal/machinecli/sweep_integration_test.go, add a field `second *hubforge.Hub` to `sweepFixture` and set it in `newSweepFixture`'s return. Remove the line `seedBeams(t, boardSecond, second.BoardDir(), \"osl-1046\", \"o-old\")` from `newSweepFixture`, keeping the o-neve seed, and drop o-old from the doc comment's sentence on what the second clone pushes. At the top of the `RenameSweepsEveryHub` step, before `runName(t, f.d, f.cwd, \"osl46\")`, add `seedBeams(t, openBoard(t, f.second.BoardDir()), f.second.BoardDir(), \"osl-1046\", \"o-old\")` with a one-line comment that the beam is pushed after the refusal's pull so only origin holds it when the rename runs. Keep the `\"o-old\": \"osl46\"` assertion. Unverified: that the step now fails when the rename no longer takes an origin-only beam in, and that the second clone's push succeeds at that point; origin of hub a gets no new commit between the fixture and the rename step, since the refusal only pulls."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:8
    summary: The change description says the refusal writes nothing, so the rename starts from the state it started from before; the refusal's checkHub pulls hub a's board from origin, so that claim is false.
    fix: "In _lym/landing/summary.md, keeping the list item's two-space indent, replace the line `The refusal writes nothing, so the rename starts from the same state it started from before.` with `The refusal pulls the first hub's board but writes no owner and no machine file; the beam the rename must take in from origin is pushed after the refusal, so only origin holds it when the rename runs.` This text assumes F1's fix; if F1 is not applied, write instead that the refusal pulls the first hub's board, so the rename starts with the origin-only beams already pulled."
---

### [MEDIUM] The rename step no longer starts from an origin-only beam

**Location:** `internal/machinecli/sweep_integration_test.go:117-158`, set up in `newSweepFixture` (lines 86-89).

**Issue:** `setName` runs `checkHub` over hub a before it refuses the colliding name, and `checkHub` calls `d.pull(boardDir)` before it reads the owners (`internal/machinecli/set.go:177`).
The production seam is `pullBoard`, a real `Bolt.Pull` (`internal/machinecli/cli.go:203-207`), and `hubsToSweep` puts hub a first (`internal/machinecli/hubs.go:85-99`).
So the refused collision step leaves o-old and o-neve on hub a's local board.
In the base version, `RenameSweepsEveryHub` ran on a fresh fixture, where o-old was held only by origin when the rename ran.
Its `o-old: osl46` assertion pinned that a rename takes in and sweeps a beam that origin alone held.
After the fold, that assertion passes as long as the sweep rewrites a beam already local, so the step no longer checks the rule the base checked.
This goes against the board entry's points that a reused fixture serves only steps that reset the state they assert on, and that every rule the folded tests checked is kept.
The other steps hold up: the collision step's switch from `Errorf` to `Fatalf` is stricter, and the forget step's dropped rename guard is held by the rename step's gate.

### [LOW] The change description misstates what the refusal leaves behind

**Location:** `_lym/landing/summary.md:8`

**Issue:** The line says the refusal writes nothing.
The refusal's pull writes hub a's local board, as F1 shows, so the reader is told the rename's starting state is unchanged when it is not.

## Rejected

- Start flow row order (focus 1): no finding. The failed hand-off row runs no lym in the hub, since `kwinplace.Arm` and `kwinplace.Spawn` cannot exec the missing path (`internal/kwinplace/child.go:67,107-112`), and pull, owners and beam start are fakes. The row asserts the places file is empty and waits for no process in the hub, so the second row starts from a hub in the state of a fresh one, and its assertions can fail as before.
- Failed step ends the flow (focus 3): no finding. Each step but the last is wrapped in `if !t.Run(...) { return }`, and every `Errorf` and `Fatalf` in a step makes `t.Run` return false. The new doc comments match the order and the shared state.
- Unfolded tests (focus 4): no finding. Every other test in the package is tier0, builds its hubs from `newStartDeps`' fakes or hand-made seams, and the gate reports 0 processes for tier0.
- Measure (focus 5): no finding. The figures 870 and 445 match `lym gate report`'s tier2 cost on septim, the before from the base's recorded cost and the after from this branch's tier2 call; tier2 sets `LYM_TEST_TIER` to `0-2`, so that call ran the changed tier1 tests. The top-level test count of 15 matches the package. The commit message states no figures, and the rubric asks the change description for them.
