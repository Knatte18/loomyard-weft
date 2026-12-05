```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it:**
- **Role texts** (`contracts/orchrole/role-autonomy.md`, `role-triage.md`, `role-slack.md`): a released line and other status lines stay in the pane, and only knock-off, held, split-ready and merge-ready lines go to `<shortname>:SLACK`. This is static prose in a stencil, so it is exempt and needs no test.
- **`internal/creelengine/slackpost.go`**: `ReleasedPhrase` is removed from `slackKindPhrases`. All this affects is the `Entry.Slug` of the `KindSlackPost` hub event that `recordSlackPost` writes (slackpost.go:102). A stray `[operator] released x:` post now records an empty slug. That is not critical: no code lands wrong, no data is lost, and no run record is corrupted. The post itself is still stored and its `What` text is still recorded. So it needs no test of its own.
- **The kept kind phrases** (knock-off, legacy knock-off through `severe halt`, held, merge ready, split ready): the remaining rows of `TestOpeningSlug` pin them (slackpost_test.go:19–35 in the diff piece). Before this diff, the `Released` row pinned the phrase that was removed. Dropping that row goes with the behaviour the decision record removes, so it is not a loosened check. No other test asserted the released phrase. A repo-wide grep for `ReleasedPhrase` in the manifest found no reference left.

**Narrow tests the diff adds:** none. The diff adds no test and only deletes one row from the existing table-driven test.

**Findings:** none.

**Tool calls:** none. I made no tool calls and created no throwaway repositories.
