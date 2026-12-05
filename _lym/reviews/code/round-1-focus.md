---
round: 1
focus:
  - "internal/boardengine/triageguard.go: does the create-write check refuse every case D5 lists (unlisted entry, bare remove, removed note with outsider_text, non-draft status, depends_on set, recipe or profile other than darn light/solid, run_settings, account, priority set, front, lane, rename, project release or cleared or foreign project)?"
  - "triageguard.go: do the merge side-effects it lets through (issues grown by removed notes, priority cleared, project order rewritten to the kept slug) match Store.carriedIssues and the merge order rewrite exactly, and does the new pure mergedOrder in merge.go leave MergeTasks behaviour unchanged?"
  - "triageguard.go and board.go: is the guard judged after applyDraftRule and stampReleases, under the write lock, on the net change from the loaded board; is a strand the record does not name refused with a way forward; does checkDiscussedPromotion still apply to the triage strand?"
  - "Skip write: does it allow only triage_skip set on a listed note whose loaded triage_skip is empty, with nothing else changed, and refuse a skip over a set reason?"
  - "taskguard.go checkTaskCreation: does it pass only the strand the record names and still refuse every other run agent?"
  - "boardcli/cli.go and runsettings.go: does role matching and record loading mirror the intake path, including a missing or unreadable record; why does runsettings.go change, and does the answer key license it?"
  - "Exports against the Goal: agentname.RoleTriage, lymdirs.TriageRecordName, hubgeom.TriageRecordPath, boardengine.TriageRecord JSON keys strand and listing, ReadTriageRecord; check the hubgeom path resolution for the empty-slug prime case."
  - "triageguard_test.go: one broad table test covering the acceptance criterion's pass and refuse rows, each refusal asserting a way forward; flag duplicate, per-helper or tautological tests per the test-economy rule."
  - "Scope and file rules: store.go untouched and the guard in its own file under the length cap; doc.go changes in boardengine and boardcli carry no tooling names; commit message claims match the diff."
---

Seed focus from the decision record's D5 and its added entries, which withdraw the release and the depends_on setting.
