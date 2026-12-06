```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to a goal point of the board entry.

Decisions. The decision record has no plan and no `Added after Discussion` entries, so the goal points come from the board entry's `## Goal` (`_lym/discussion/decision-record.md:15-18`):
- G1: once the tackler's verdict is read, end and remove its strand, as the failure paths already stop it.
- G2: a test shows that a tackler call whose run finishes with a verdict leaves no live strand behind.

Per change:
- C1: `stopAndConclude` is added and called from `concludeWait`'s verdict branch (`internal/sheddriver/tackler.go:312`, `:393-401`). This is the spawn and re-attach path. Traces to G1.
- C2: `settleExisting`'s verdict-on-disk branch now goes through `stopAndConclude` with `StopStrand(attempt.StrandGUID)` (`tackler.go:159`). This is the re-run path. Traces to G1: the entry says "once the tackler's verdict is read", and this branch reads it too.
- C3: the `concludeWait` doc comment gains a line about the stop (`tackler.go:303-304`). Forced by C1.
- C4: `doc.go` gains two lines on ending the strand and logging a failed stop (`internal/sheddriver/doc.go:162-163`). Forced by C1 and C2, since the package doc describes the tackler's behaviour.
- C5: the test fake tracks live strands, and `runStops`/`wantStops` are replaced by a "no live strand" assertion plus a doc line in `TestTacklerCall_SpawnPath` (`tackler_test.go:27-28`, `74-77`, `92`, `113`, `265`, `426-431`). Traces to G2. The test's verdict rows, such as "fresh stop … concludes the verdict" (`:302-305`), now fail if a strand stays live.
- C6: `TestTacklerCall_Rerun` rows expect `wantStopped` for every verdict-read path, and one row is renamed (`tackler_test.go:546-651`). Forced by C2: these existing rows' expectations change because the re-run path now stops the strand.

Per decision:
- G1 is built by C1 and C2, with C3 and C4 as forced edits.
- G2 is built by C5, with C6 as a forced edit.

Findings: none. No change lacks a goal point to trace to, and no goal point lacks a change. One thing worth noting: G1 says "end and remove" the strand, and the diff relies on shuttle's stop verb to remove it. `stop.go:49-74` and `:162-171` show both stop forms call `removeStrandIfPresent`, so the diff builds that part of G1 and no separate scope gap exists.

Tool calls: none; my context already held everything this lens needed. I created no throwaway repositories.
