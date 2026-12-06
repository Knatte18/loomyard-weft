```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens. I found no findings.

**Critical behaviours and the test that pins each:**
- **Which released tasks count** (kind, draft/done/abandoned status, a `running · …` status, a nil status, the beam filter with the prime as the empty beam). A break here would drop a pointer the orch needs. Pinned by `TestReleasedRunSettings_TurnARequestOnOnlyForAReleasedTaskOfTheOrchsBeam` (`internal/orchcli/rolerequests_test.go:251-307`), in the rows QueuedTaskSetsTheKey, RunningTaskSetsTheKey, DraftTask, DoneTask, AbandonedTask, Note, TaskOfABeamSeenByThePrime and TaskOfABeamSeenByThatBeam.
- **Own settings win over the profile; the named profile; the default profile of the default recipe.** Pinned by the same test's rows OwnSettingOverTheProfile, NamedProfileSetsTheKey and DefaultProfileOfTheDefaultRecipe.
- **What turns a key on** (a true boolean, a list naming a row, an empty list, a different key). Pinned by the same test's rows ListNamingARow, EmptyList, OtherKeySet and QueuedTaskSetsTheKey.
- **A profile that does not resolve is an error.** Pinned by the same test's UnknownProfile row.
- **The `request_unpointed` line renders exactly when a request is off.** Pinned by `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` (`internal/orchengine/prompt_test.go:176-182`). Its rows NoRequestAtFull, CodeReviewAtHalts and DriftAndRowsAtOff expect the line, and NilSeamsReadOffWithEveryRequest expects it absent.
- **A failed board, profile or default-recipe read turns every request on** (`roleRequests`, `releasedRunSettingsAt`). No test pins this. Neither a lost record nor a wrongly landed run follows from a break here, and the fallback line still renders, so it is not critical and no finding.

**Narrow tests and economy:**
- The new table is one table-driven test. Its rows are distinct, and no existing test already covers what they cover: the only earlier test in the file pins the key registry.
- Expected values are literals, so no row is tautological.
- The `prompt_test.go` assertion reads the substring "that no line above names", but it pins whether the conditional renders, not the wording. Like the file's existing backtick-name checks, I don't count it as a static-prose assertion.

Findings: none.

Tool calls: none. Throwaway repositories created: none.
