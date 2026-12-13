---
round: 1
focus:
  - "Runner error contract: `runQuarryGit` (internal/planglyph/repo.go) returns `gitexec.Run`'s errors into quarry v0.7.0, where `gitsrc.Open` and `VerifyRevision` replace any runner error with not-a-repository or unknown-revision. Trace what a floor error, a freeze refusal or a failed start now reads as on every `openRepo` caller, not Delta alone, and whether the comments in delta.go and repo.go describe that correctly."
  - "Behaviour under the overrides: compare what `gitexec.Run` adds (confinedArgs in confine.go and repoconfig.go, childEnv, hooks directory) with quarry's former `ExecGit`. Settle whether any quarry git call now returns different bytes or different changed paths, for instance the working-tree diff and `ls-files --exclude-standard` in a repository that relies on a filter or other overridden config, and whether that matters to Delta's consumers."
  - "New git dependency reach: list the paths that now go through gitexec because `openRepo` does (Resolve, EncloseAt, TOC, Glyphs, the plan gates, the `lym quarry` verbs) and check that none is run with a root, environment or package boundary that gitexec or the repository's PATTERN rules do not allow."
  - "Stated facts about gitexec: the diff reworded the `CheckFloor` sentence in internal/gitexec/doc.go and removed a Bound line. Check the other places that describe who spawns git outside the exec core or why `CheckFloor` is exported, including the function's own doc comment and docs/, for agreement with the new state."
  - "The new subtest in internal/planglyph/delta_integration_test.go: settle whether each planted program (fsmonitor, clean filter) would actually run during `Delta` without the runner, so the empty-markers assertion is not vacuous, and whether the test and the change description claim more than it exercises (the freeze is not run under go test)."
  - "Scope: confirm no other non-test place in lym opens a quarry repository or reaches quarry's default runner, and that the quarry v0.7.0 bump brings no change in quarry's answers that lym consumes beyond the runner option."
---
Seeded from the diff (one commit, cbe1830b3) and the decision record.
No plan directory exists, so the decision record's `## Change` section is the answer key.
