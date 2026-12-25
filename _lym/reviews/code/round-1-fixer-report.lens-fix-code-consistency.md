```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers every member of each finding's set.

**Findings whose set I left unchecked:** none.

**LOW:** `docs/overview.md:2950` still states the F2 default without its exception.
- F2 added "It stays in the root when there is no such project, or when that project is done or held by a run." to `contracts/stencils/loom/loom-fragment-run-limits.md`.
- The overview's twin reads "When the write names no `project`, the note goes into the project of the run's task, or into the beam on the beam's own run,".
- A grep of `docs/overview.md` for "stays in the root" and "takes no new member" found nothing, so the exception appears to be stated nowhere there.
- `internal/boardengine/doc.go:521-522` already states it.

The other sets agree:
- **F1:** the preamble and the index entry give the same outcome. No other file in the grep cites the study's status.
- **F3:** only `upsert`, `upsert-batch` and `merge` pass `ProjectNotice`. `upsert`'s help was left alone on purpose.
- **F4:** `internal/boardengine/doc.go:510-522` agrees with the new `HubShortname` comment.

I made 7 tool calls, one over the cap of 6. I created no throwaway repository.
1. Grepped for `ProjectNotice` and notice help texts in `boardcli` and `boardengine`: my context did not show every verb that emits the notice.
2. Grepped for `filed_by`, `HubShortname` and `hubRunSlug`: my context lacked the other docs of the shortname.
3. Grepped for other statements of the default-project rule: my context showed only the fragment.
4. Grepped for references to the study: my context showed only its own files.
5. Read the rule's passages in the two package docs and the `cli.go` help near lines 625 and 1188: my context lacked them.
6. Grepped `docs/overview.md` around the rule and for the exception: my context lacked that passage.
7. Read the `cli.go` help near line 212: I needed to know which verb it belongs to (`promote`, which is unaffected).
