```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1, F4 and F5 change set.

Findings whose set I left unchecked: none.

1. **MEDIUM** — `docs/overview.md:2408` (the autonomy module's offer paragraph, twin of the F1 edit in `internal/autonomyengine/doc.go:66`)
   - **Summary:** the overview still says every unparked draft is offered, but raddle-filed drafts are now skipped.
   - **Evidence:** it reads "At `full`, each dobby's autonomy module offers the orch every draft task under its worktree that stands under no park". `internal/autonomyengine/release.go` (`qualifies`) also requires `!raddleFiled(task.Slug)`. This also makes a project with a raddle-filed draft member unoffered, through "once every draft member qualifies".

2. **LOW** — `_lym/landing/summary.md`, `## Tests` and `## What changed`
   - **Summary:** the change description was updated for F1's behaviour only.
   - **Evidence:** `## Tests` lists the `TestFileRaddle` and `TestRaddleFile` rows, but not the new filed-draft rows in `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` or the assertion that a landed release is not repeated. `## What changed` does not mention the new `parts_released` state key.

The F5 set is complete: all `RaddleFileDeps` fillers (`loomcli/raddlewiring.go`, `testkit/envkit/envkit.go`, `shedrecipe/fixture_test.go`, `loomshed/raddlefile_test.go`) set `ReleaseParts`.

Tool calls (all read-only, no throwaway repository created):
- grep for `notice_sent`, `NoticeSent` and `ReleaseParts`: my context did not show every mention of the state key and seam across the repository.
- grep for draft-offer and raddle-draft statements: my context held only a partial docs search.
- grep for `RaddleFileDeps{`, `CreateBeam:` and `planOffers(`: to rerun the set of fillers and callers.
- read of `docs/overview.md` spans, the draft-offer stencil and `role-triage.md`: my context showed only single matching lines or none of them.
