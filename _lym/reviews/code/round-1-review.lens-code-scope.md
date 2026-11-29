```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and checked each goal point for a change that builds it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds one Idea paragraph, and the record has no `Added after Discussion` entries.
- G1: the dobby checks each listed run's `beam.autonomy` value on its own tick, whether or not it posts a mail.
- G2: it posts a refusal through the same `runAutonomyStamps` episode, so a mistyped level never passes unseen.

**Per change**
- C1, the `Runs` seam in `hubDobbyDepsStarting` (`internal/beamcli/dobbydeps.go:432-438`): it reads `autonomy.level(run.Slug)` for every run that `battencli.DobbyRuns` returns. This builds G1. `drivePasses` calls `Runs` on every scheduling tick (`internal/dobbyengine/passes.go:203`, reached from `tick` at `internal/dobbyengine/loop.go:744`). Because the read goes through the shared `autonomy` instance, C1 also builds G2.
- C2, `runAutonomyStamps.level` split out of `stamp` (`dobbydeps.go:155-164`): it is the read-and-tell half that C1 calls, and it shares the episode in `tellRefusal`. Builds G2.
- C3, two new lines in the `runAutonomyStamps` type doc (`dobbydeps.go:140-141`): forced by C1, which makes the old doc incomplete.
- C4, two new lines in the dobby section of the `beamcli` package doc (`internal/beamcli/doc.go:217-218`): forced by C1.
- C5, the stamp test's setup, value writer and creel log read moved into file-level helpers (`orchMailHub`, `writeAutonomy`, `postedMails`, `refusalPrefix`, `postedMail` in `dobbynoticestamp_integration_test.go`): forced by C6, which shares them. The table rows only swap `slack.Shortname` for the returned `shortname`.
- C6, the new test `TestHubDobbyDeps_RunListingPostsARefusedAutonomy`: test of C1, so it traces to G1 and G2.
- C7, the test file's header line, which now names the listing proof: forced by C6.

**Per decision**
- G1: built by C1, with C2 as the means.
- G2: built by C1 and C2.

**Findings:** none.
- Every change traces to G1 or G2, or is an edit that a traced change forces (a doc, a test, or the shared test setup).
- Both goal points are built.
- No `Pattern-Departure:` trailer is present in `git log 9ebfe5d61..HEAD`, and none is needed.
- Listing done runs is inside "each listed run".
- Runs that `DobbyRuns` drops, and ticks that do not schedule, list no runs, so the goal's "listed run" does not reach them. That makes them a correctness question for another lens, not a scope gap.

Tool calls: none. My inherited context already held the record, the board entry, the diff, the commit log and the `Runs` callers.
