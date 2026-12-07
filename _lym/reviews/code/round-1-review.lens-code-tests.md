```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for a test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. The release writes `depends_on` from a shared module label, and a shared type label alone adds no edge. Pinned by `TestModule_ReleasesTheDraftTasksAtFull` (internal/autonomyengine/release_test.go:788).
2. A parked draft stays draft. Pinned by the same test (release_test.go:791).
3. A project releases only once every draft member qualifies, then all members go together. Pinned by the same test (release_test.go:794-807).
4. The release posts one information line to the orch and records a hub event. Pinned by the same test (release_test.go:808-823).
5. The release drops a candidate that already waits on the task, directly or through other tasks, so the board's cycle check never refuses the write. Wrong edges here land wrong `depends_on` on the board, or get a release refused on every tick. **No test pins it.** No test reaches `reaches` or the cycle drop.
6. The release adds an edge to a task released ahead of it in the same tick. **No test pins it.** The fixture's `draft` and the project members share no module label.
7. The release reads each draft again and drops it when it is no longer draft or the board refuses it. This is the D5 clause, and a break lands a wrong release. **No test pins it.**
8. A held round is held once, with a note naming its findings, and one held line goes to Slack. Pinned by `TestModule_HoldsARoundTheTableHoldsAtFull` (internal/autonomyengine/held_test.go:258-265).
9. A `settle: operator` halt is held with no further line, and nothing is held at `halts`. Pinned by the same test (held_test.go:268-294).
10. Which escalated rounds `RoundHeld` holds. Pinned by `TestRoundHeld` (internal/arbiterstop/heldround_test.go:86).
11. A question of a held run is settled unanswered instead of being forwarded as a question. **No test pins it.** The held test hands only `KindRunNotice` items.
12. The sweep's skip list, its "once" record and the motif write. Pinned by `TestTriageAgent/ASweepLineTakesTheNotesTriageDidNotTakeOnce` (internal/dobbyengine/triageagent_test.go:468).
13. The triage guard admits recipe motif and refuses any other recipe. Pinned by `TestTriageStrandGuard`, cases `MotifTaskOfAListedNote` and `RecipeRaddle` (internal/boardengine/triageguard_test.go:129, 156).
14. The tidy agent's note removal appears only where `tidy-remove-note` reads lym. This deletes board data. **No test pins it.** `TestTidyPrompt` (internal/dobbyengine/tidy_test.go:451) never sets `RemoveNotes`, and no test in the repo names `RemoveNotes`, `remove_notes` or `tidyRemovesNotes`.
15. The rows flip to lym at full. Pinned by `TestDecide_ActionRows` (internal/stopclass/stopclass_test.go:126-143).

**Findings**

- **MEDIUM, design.** internal/dobbyengine/tidy.go:117 (`TidyPrompt` / `tidyRemovesNotes`): no test pins that the removal permission is gated on the `tidy-remove-note` verdict. A break would let the tidy agent delete notes at off or halts. Evidence: `TestTidyPrompt` at tidy_test.go:451-490 never sets `RemoveNotes`; a grep for `RemoveNotes|remove_notes|tidyRemovesNotes` in `*_test.go` finds nothing. Fix: add rows to `TestTidyPrompt` that assert the removal step stands with `RemoveNotes` set and is absent without it.
- **MEDIUM, design.** internal/autonomyengine/release.go:540 (the cycle drop in `planReleases`): no test pins that a candidate waiting on the task is left out. A break makes the board refuse the release on every tick. Evidence: the fixture in `TestModule_ReleasesTheDraftTasksAtFull` (release_test.go:742-750) has every `depends_on` empty. Fix: add a running task that waits on `draft` and shares its module label, and assert the edge is absent and the release passes.
- **MEDIUM, design.** internal/autonomyengine/release.go:612 (`release`, the D5 re-read and refusal drop): no test pins that a release the board refuses is dropped and recorded once, or that a task no longer in draft at the re-read is not released. Evidence: `TestModule_ReleasesTheDraftTasksAtFull` has no board refusal and no change between the read and the write. Fix: in the same test, make one release refuse, for example a draft member under a project the board refuses, and assert it stays draft with one drop event across two ticks.
- **LOW, design.** internal/autonomyengine/module.go:150 (`dispatch`, a held run's question): no test pins that such a question is settled unanswered and posted rather than asked. A break leaves a relay entry for a question nobody answers. Evidence: held_test.go:246-252 hands only `KindRunNotice`. Fix: hand one `KindQuestion` item with an ID in `TestModule_HoldsARoundTheTableHoldsAtFull`, and assert it is settled unanswered and no forward entry is recorded.

**Narrow tests a broad test could hold:** none. Each new test is one broad test per surface, and the new cases are rows or subtests in existing tests.

**Tool calls**
1. grep of the test files for `RemoveNotes`, `remove_notes`, `ActionTidyRemoveNote` and `reaches(`: my context held no test sources beyond the diff.
2. grep for the `TidyPrompt` tests: to confirm whether any test exercises the removal flag.

I created no throwaway repositories.
