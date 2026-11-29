```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's goal points, and each goal point back to the changes that build it.

**Decisions** (the record holds the board entry's `## Goal` only, and has no `Added after Discussion` entries):
- **G1:** at `stops`, a normal landing sends one line, at `landed`, and no line while it is landing.
- **G2:** a Land or Worktree-Teardown failure, a halt or a pause still sends its line as today.
- **G3:** at the `unattended` autonomy level, the orch still hears of each landing through that one line.

**Per change:**
- **C1:** `watchStop` no longer counts a child state of `done` as a stop, and the change adds the `childStateDone` const (`internal/dobbyengine/runwatch.go:293-294`, `internal/dobbyengine/runnotice.go:43-44`). Traces to G1.
  It keeps the `BattenState != runStateRunning` stop and the derived-state switch, which carries G2.
- **C2:** the `watchStop` doc comment and the `doc.go` stop paragraph are rewritten (`internal/dobbyengine/runwatch.go:280-284`, `internal/dobbyengine/doc.go:192-195`). Forced by C1, since both documents described the old predicate.
- **C3:** the `[run watch]` passage in `contracts/orchrole/orch-role.md:103-104` now says a `landed` line reports a landing and is no stop. Traces to G3.
  G3 has the orch hear of each landing through that line so it can follow the runs, rather than open a stop investigation. The rule document C1 made the sole landing line stale is also an edit C1 forces.
- **C4:** in `internal/dobbyengine/runwatch_test.go:287-315,341`, one case is renamed and its expectation changed, `StopsTellsOnlyTheStops` changes its expectation, and two cases are added. All of it is forced by C1.
  `ANormalLandingPostsOnlyItsLandedLine` pins G1, and `AHaltedLandingPostsItsLine` pins G2.

**Per decision:**
- **G1:** built by C1, documented by C2, tested by C4.
- **G2:** no code change is needed, because the batten-state and derived-state stops are left as they were (`internal/dobbyengine/runwatch.go:289-294`).
  C4's `AHaltedLandingPostsItsLine` tests it, and so does the existing `BattenBlockedAtLandOverADoneChildPostsItsLine`.
- **G3:** built by C3. The watch never reads `beam.autonomy`, so the `landed` line goes out at every autonomy level (`internal/dobbyengine/runwatch.go:170-223`). Turning `beam.land_notice` on still suppresses it, unchanged (`internal/dobbyengine/runwatch.go:214`).

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

I made no tool calls.
