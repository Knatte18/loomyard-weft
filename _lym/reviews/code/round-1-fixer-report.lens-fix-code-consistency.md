```yaml
lens: fix-code-consistency
outcome: reported
```

fix-code-consistency: checked the F1 and F3 change sets against their sibling tests, docs and comments.

Findings I left unchecked: none.

No findings.

- **F1 (tests that write a resume mark):** five places call `WriteResumeMark`.
  - The two tests the diff had stripped of `withSkills()` are `internal/orchengine/watcher_test.go:1634` and `internal/orchengine/watcher_compact_test.go:581`. The fix restored `withSkills()` in both, and both now expect the skills call.
  - `TestWatcher_ClearCycleTypesThePointerWhenTheMarkPredatesTheBaseline` (`watcher_test.go:1673`) still runs without skills. The diff never touched it: a clear always had the skills step, so it falls outside F1's premise.
  - `state_test.go:236` round-trips the mark only and has no reload.
- **F3 (comments claiming the skills load before the pointer):** the search found the two rewritten comments.
  - `orch-template-restart.md:3` is about a resume with no skills turn, which is correct and outside F3.
  - `internal/orchengine/watcher.go:133` says the skills step runs "before the pointer". It describes the order of the steps, which still holds: when the hook delivers the pointer, the pointer step types nothing. The fix did not touch it and it is not false, so it is not a finding.
  - The reload-sequence section of `doc.go` (lines 179–188) agrees with the new wording.
  - No other orch stencil says anything about skills.

No throwaway repositories created.

Tool calls:
1. Grepped for `WriteResumeMark` in the tests and for skills-before-pointer wording in contracts and internal. This reran both findings' set searches, which my context did not hold.
2. Grepped `doc.go` and the orch stencils for "skill", to check the siblings of the rewritten comments that my context had not shown.
