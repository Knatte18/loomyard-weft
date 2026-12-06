```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens. I checked which behaviours are critical, which tests pin them, whether the tests are redundant or narrow, and whether any expected value is tautological.

**Per critical behaviour, the test that pins it, or none**

None of the behaviours the diff adds is critical as the lens defines it. The overview only reads and draws: `DobbyRunCells` "writes nothing" (`internal/battencli/overview.go:396`). A break therefore lands no wrong code, loses no data and corrupts no record or run state, so no missing-test finding follows. Each behaviour and what pins it:

- **Weaver attempt-to-session attribution by strand name, tokens with forks.** Pinned by `TestWeaverAgents` (`overviewweave_test.go:30`). The expected values are hand-computed literals: 2100 = 100+1000+900+10+90, and 5100 cached. It covers the case of a session with no name.
- **Webster fork, recovery and master attribution.** Pinned by `TestWebsterAgents` (`overviewweave_test.go:67`). Its rows are: the terminal last fork takes the batch status, an earlier master's fork, a recovery that ended, the last recovery done, the master's fork not yet attributed going to the current batch, the master's own tokens, and a missing master giving nil. The literals check out.
- **Batch, agent and total token sums, card count, column layout, stopped and running agent states.** Pinned by the two changed rows of `TestOverviewRunCells` (`overview_test.go:362–439`). The literals are independent: 412.5k shows as `412k`, 492.5k as `492k`, 1.5M+2.0M as `3.5M`, and Merriam from 90 to 25 minutes ago as `1h05m`. No assertion of the base rows was widened or dropped: state, time and cards are still asserted.
- **Transcript cache.** Pinned by `TestWeaveSessions_ReadsAgainOnlyWhatChangedOnceTheRefreshPasses` (`overviewweave_test.go:142`). It checks that nothing is read again within the refresh, and that after it only live, changed and new sessions are read again. Not critical.
- **`resolveChildImplementer`'s wiring.** This covers choosing the Weaver or webster state, a load error or nil state leaving the agents out, and handing the live master id. No test covers it. It is not critical, so this is no finding.

**Findings**

1. **BLOCKING · design · `internal/battencli/overviewweave_test.go:30-123,125-178`**
   The new tests hand-write the state, records and output of other repository modules, which `PATTERN-test-stand-ins` forbids for new tests:
   - `weaverengine.AttemptState`, at lines 49–53;
   - `websterengine.State` with `runplan.State` and `BatchState`, at lines 88–99;
   - `shuttleengine.SessionRead` and `TranscriptRead`, which is the output `claudeengine.ReadSession` produces in production, at lines 35–47 and 77–87.

   The tests also add `countingTranscripts`, a fake of `shuttleengine.TranscriptReader`, a seam that production fills with `claudeengine` through `shuttleengines.RecordReaders`.

   The rule's evidence, in `pattern/PATTERN-test-stand-ins.md`:
   - "A test never hand-writes another module's state, records, config or output."
   - "A record of another module is written by that module's own writer."
   - "when another module fills the seam in production, the fake simulates that module."
   - "No change adds a stand-in this rule forbids."
   - Under "Something outside the repository": a stand-in sits below the one module that reaches the outside thing, and answers only with recordings shared through a kit. `internal/testkit` has no transcript kit.

   Fix:
   - Write the Weaver and webster state through `weaverengine.SaveState` and `websterengine.SaveState` in `t.TempDir()`.
   - Drive the attribution through `resolveChildImplementer` or `read` over the real engines' reader, fed with recorded Claude transcript files under a config directory. That stands in for the outside thing alone, below `claudeengine`.
   - Or move the transcript-side cases into the owning module's tests.

2. **LOW · consistency · `internal/battencli/overviewweave_test.go:30,67`**
   `TestWeaverAgents` and `TestWebsterAgents` are tests of two unexported helpers. Both feed one public surface: `resolveChildImplementer` feeding `DobbyRunCells.Of`.
   One broad test could hold both: a table over the two implementers that drives `resolveChildImplementer` from state files saved in a temp dir. Making that change also resolves finding 1.
   Evidence: `overview.go` diff hunk at lines 513–556 (`resolveChildImplementer` calls `weaverAgents` and `websterAgents`). `PATTERN-test-speed`'s Test economy: "An unexported helper is tested through the surface that uses it."

I created no throwaway repository.

Tool call: listed `internal/testkit` and searched it and the standing-fakes inventory for a transcript kit or recording. My context lacked whether a shared transcript stand-in already exists; it does not.
