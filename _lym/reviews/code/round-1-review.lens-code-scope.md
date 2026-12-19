```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff `57c226c71..HEAD` to the goal points of the decision record.

**Decisions.** The decision record has only `## Goal`, with no `Added after Discussion` entries and no rulings. Its goal points:

- **G1 (Seen):** each landing's deploy holds every run's next pass until the longest pass in flight ends. This states the problem and builds nothing.
- **G2 (Idea a):** measure from the dobby's log how long the hold stands after a deploy, over a day of landings.
- **G3 (Idea b):** if the hold costs runs real time, let passes start again once it has stood past a set time.
- **G4 (Idea c):** re-exec at the next moment with no pass in flight.

**Changes and what they trace to.**

- **C1: the bounded hold.** This covers `reexechold.go`'s `reexecHoldBound` and `holdsPassesForReexec`, the `reexecHeldSince` field in `loop.go:681-684`, and `tick` now calling `d.holdsPassesForReexec(now)` (`loop.go:881`). It traces to G3.
- **C2: the hold-start and lift-at-bound log lines** (`reexechold.go:26-33`). These trace to G2: they make the standing time readable from the log in future.
- **C3: wording updates.** The `doc.go:49-50` bullet, the `Deps.BinaryReplaced` comment (`loop.go:96-98`) and the `tick` doc line (`loop.go:876`) all describe the bound. C1 forces these edits.
- **C4: the reflowed landed-line bullet** (`doc.go:501`). The C3 bullet adds one line, and this reflow keeps `doc.go` at the 1000-line cap that `PATTERN-file-length` sets. `wc -l` shows exactly 1000 lines, and commit `3dfe57a` says so. C1 through PATTERN-file-length forces this edit, so it is not new scope.
- **C5: the new `passes_test.go:739-760` subtest.** C1 forces it, since it tests the new behaviour.

**What builds each decision.**

- **G1:** nothing needs to.
- **G2:** C2 builds the means to measure, but no change builds the measurement the goal asks for. See F1.
- **G3:** C1 builds it, with C3, C4 and C5 following from it.
- **G4:** no diff change is needed. Once `passesHeld` is false the existing `CheckBinary` guard in the loop (`loop.go:820-831`, which requires `len(d.flights) == 0`) re-execs at the first moment with no pass in flight. The code at `holdsPassesForReexec` (`reexechold.go:24`) and its doc comment state this.

**Findings**

1. **F1: MEDIUM, class `scope`.**
   - **Location:** `_lym/landing/summary.md`, the `## Why five minutes` section, against goal G2.
   - **Summary:** the Idea asks for a measurement from the dobby's log over a day of landings, made before choosing to bound the hold. The run measured one morning (2026-12-19) and inferred the hold start from landing times on main. It read one deploy's binary timestamp, and the summary itself calls the figures estimates because the log had no hold-start line. So the measurement G2 asks for, which is meant to decide G3's "if it costs runs real time" and to set the bound, was not done in the form asked for.
   - **Evidence:** `_lym/discussion/decision-record.md:11-12` against `_lym/landing/summary.md`, the `## Why five minutes` paragraphs.
   - **Fix:** take the measurement from the new log lines over a day of landings and state the five-minute value against it. Or defer this to the run's parent, who rules whether the morning's estimates are enough.

Nothing in the diff traces to no decision.

Tool calls: none. Everything came from the inherited context. I created no throwaway repositories.
