```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the amended entry's decisions.

**Decisions**
- G1 (Goal, Idea ¶1): the sweep covers the `trustServer` and `fakeInbox` additions and the dobby intake seams.
- G2 (Goal, Idea ¶2): test the GitHub reads against real GitHub on a network tier.
- G3 (Goal, Idea ¶2): test `unrecordedOpenIssues` and `bugNotes` over a board written through boardengine's writer.
- A1a (Added after Discussion): test the `unrecordedOpenIssues` filter and `bugNotes` over a board written through boardengine's writer.
- A1b (Added after Discussion): move the dobbyengine intake seam tests onto the real beamcli wiring wherever the seam is not GitHub.
- A1c (Added after Discussion): add no tier and no real-GitHub test, and leave `trustServer` and `fakeInbox` in place. This overrides G2 and the stand-in part of G1.
- A1d (Added after Discussion): file the GitHub half as its own note. That is a board write, so the committed diff cannot show it.

**Changes and what they trace to**
- C1, `internal/beamcli/dobbyintake.go`: the filter moves into `unrecordedIssues`, and the GitHub read now runs before the board load. Traces to A1a and G3, since the split is what lets the test reach the filter without GitHub. The reorder follows from the split and is not separate scope.
- C2, `internal/beamcli/dobbyintake_integration_test.go`: a tier1 test of `Level`, `Notes` (`bugNotes`), `EntriesCreated` and `unrecordedIssues` over a board written through `UpsertTask`, `SetStatus` and `ImportIssue`. Traces to A1a and G3. It covers A1b only from the beamcli side and moves no dobbyengine test.
- C3, `docs/research/no-fake-other-modules/mail-board.md`: two new `dobbyengine` rows. This doc is the inventory G1's sweep works from, so C2 makes it stale and C3 is forced.

**Decisions and the changes that build them**
- G1: the intake seams part is C2 and C3, in part. The `trustServer` and `fakeInbox` part is deferred by A1c.
- G2: none, as A1c asks.
- G3 and A1a: C1 and C2.
- A1b: none. `internal/dobbyengine/intake_test.go` is unchanged.
- A1c: met. The diff adds no tier and no GitHub test, and touches neither file.
- A1d: not visible in the diff, and outside this lens.

**Findings**

1. Severity MEDIUM, class `scope`.
   - Location: `internal/dobbyengine/intake_test.go:81-120` (`daemonOver`'s `Intake` closures).
   - Summary: A1b's ask to move the dobbyengine intake seam tests onto the real beamcli wiring for the non-GitHub seams is not built.
   - `Level`, `Notes` and `EntriesCreated` are still hand-written closures standing in for beamcli. No commit in the range carries a `Pattern-Departure:` trailer, and the record has no added entry that relieves the ask. The only justification is the writer's own claim in `_lym/landing/summary.md` ("Design decisions", second bullet): the intake step is unexported, beamcli imports dobbyengine, and the move would need an exported tick entry that only tests call.
   - That claim does not hold against the code. `dobbyengine.Run` (`internal/dobbyengine/loop.go:272`) is exported and called in production, and it runs the intake step through `Deps.Intake` (`loop.go:233`, `loop.go:873`). So a beamcli test could drive the intake over `hubIntakeDeps`, though driving the whole daemon would be heavy.
   - C2 pins the board side of the contract from beamcli, so the gap is partial.
   - Fix: either drive the intake cases through `dobbyengine.Run` over the real `hubIntakeDeps` in beamcli, or take the deviation to the parent for a ruling.
   - Evidence: `_lym/discussion/decision-record.md:27`; `internal/dobbyengine/intake_test.go:81-120`; `internal/dobbyengine/loop.go:233,272`; `_lym/landing/summary.md`, "Design decisions".

No other change lacks a decision behind it.

Tool calls: none. The context already held everything this lens needed. I created no throwaway repositories.
