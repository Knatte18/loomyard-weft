```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: I checked each critical behaviour the diff adds against the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. A line at `full` starts one agent, records a `triage` event and posts nothing. The launch has no context cap. Pinned by `TestTriageAgent/ALineAtFullStartsOneAgentAndHoldsTheNextLine` (`internal/dobbyengine/triageagent_test.go:157-181`).
2. At most one agent per dobby. A second line does not go, `LineOwed` stays set and its note stays unseen. Pinned by the same subtest (`triageagent_test.go:183-197`).
3. The triage record names the strand and the listing at the start, and is removed at the conclusion. Pinned by `recordListing` in the first subtest and in every `concluded` row (`triageagent_test.go:173, 276`).
4. The line's notes stay out of the seen set while the agent runs. Pinned (`triageagent_test.go:179`).
5. A settle records one `lym-settle` event with the strand as actor, delivered as a wake or batched. Pinned by the rows `ASettledReportPostsItsLymSettle` and `ASettledReportIsBatchedWhileOrchWakeBatchedListsLymSettle` (`triageagent_test.go:214-224, 268-275`).
   - The harness's `Report.Level` is nil, so a fallback to `Report.Level(slug)` would fail the batched row.
   - A regression to `Triage.Level` would still pass: the harness sets both the worktree level and the note level to `full`.
   - That narrower gap risks a wrong delivery path, not lost data or corrupted state, so it is no finding.
6. An escalate, an unreadable report and the deadline each owe the orch the line, ending with the tasks made, the notes removed and the reason, with the skipped note left out. Pinned by the three hand-on rows (`triageagent_test.go:225-237, 264-266`). An unreadable report before the deadline concludes nothing: pinned at `triageagent_test.go:252-257`.
7. Skipped notes enter the seen set on a settle and on a hand-on, and a cleared skip is listed on the next line. Pinned in every `concluded` row (`triageagent_test.go:279-288`).
8. A skip cleared while the agent runs: the note is held, then unheld and seen at the conclusion, and listed on the next line. Pinned by `ASkipClearedWhileTheAgentRunsIsListedAfterTheConclusion` (`triageagent_test.go:292-317`).
9. A hand-on that fails is retried, and its notes stay unseen until it posts. Pinned by `AHandOnThatFailsIsRetriedAndItsNotesStayUnseen` (`triageagent_test.go:319-343`).
10. A failed start posts the line as today and leaves no agent and no record. Pinned by `AFailedStartPostsTheLineAsToday` (`triageagent_test.go:345-357`).
11. A line at `halts` goes to the orch unchanged. Pinned by `ALineAtHaltsGoesToTheOrchUnchanged` (`triageagent_test.go:359-372`).
12. A restarted dobby concludes its agent from the state record. Pinned by `ARestartedDobbyConcludesItsAgentFromTheStateRecord` (`triageagent_test.go:374-390`).
13. The three `stopclass` rows read none, none, lym. Pinned by `TestDecide_ActionRows` (`internal/stopclass/stopclass_test.go:178-180`). The rendered rows are held by the existing overview-table test, which the `docs/overview.md` hunk keeps in step.
14. A board write by a triage strand is important. Pinned by the row `ATriageAgentsBoardWriteIsImportant` (`internal/hubevents/hubevents_test.go:272`).
15. The defaults are `sonnet` and 20, and a value below 1 is refused. Pinned by `defaultsWith` in `TestLoadConfig` and the row `a triage_agent_timeout_min of 0 is refused` (`internal/dobbyengine/config_test.go:67, 118`).
16. The triage role gets launch parity on every engine. Pinned by the producer-table entry `buildTriageAgent` (`internal/shuttleparity/producers_test.go:109, 405-421`).
17. Due notes enter the due-listed set at the conclusion: no test asserts it. Breaking it re-lists a note as due; it loses no data, so it is no finding.
18. If the state write after a start fails, the strand is stopped and the record removed. No test pins it; finding F1.

**Narrow tests:** none. Every new case is a subtest or a table row of `TestTriageAgent`, or a row in an existing table (`TestDecide_ActionRows`, `TestImportant`, `TestLoadConfig`). No expected value is computed by calling the code under test, so none is tautological.

**Findings**

- **F1**
  - severity: LOW
  - class: design
  - location: `internal/dobbyengine/triageagent.go:268-279`
  - summary: When the state write after a successful start fails, `startTriageAgent` stops the strand and removes the record (`d.endTriageAgent(agent)`). If that broke, an untracked agent could keep writing to the board under a record that stands, and no test would fail.
  - evidence: `triageagent.go:268-279`, and `triageagent_test.go`, where no subtest makes `UpdateState` fail after a start.

I made no tool calls and created no throwaway repository.
