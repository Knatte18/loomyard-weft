```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the F2–F8 change set agrees with its sibling code, tests, docs and role texts.

**Unchecked finding sets:** none. F1 is the parent's decision and was left alone. F7 and F8 are single sites, and the hand-on path reaches F7's site through the same `Notes` closure.

**Findings**

1. **LOW**, changed text: the F3 exception in `contracts/orchrole/role-triage.md` ("A task that stays in a project other than … is left a draft").
   - **Summary:** an earlier sentence in the same file was left as it was and now disagrees.
   - **Evidence:** `role-triage.md:38` says "So does each of yours, unless the line asks you to release it in the same step." A task left in an ordinary project now comes back as a draft offer even when the line asks for the release.

2. **LOW**, changed text: F2's rule in `orchReleases`, that a line of two or more notes also needs the bundled-fixes level.
   - **Summary:** `docs/overview.md` and `internal/dobbyengine/doc.go` got the new condition, but the action comment in `stopclass` did not.
   - **Evidence:** `internal/stopclass/actions.go:49` still says "A triage line there also asks the orch to release each task it makes in the same step." A line of two or more notes at `full` no longer asks when the bundled-fixes project reads below `full`.

**Tool calls**
- Grep for the same-step release and `orchReleases` sites: my context did not show which other files state or call them.
- Grep for module-wait wording: my context did not show the other descriptions of the wait set.
- Read of `actions.go:44-52`, `triageagent.go:495-520` and the test's doc comment: my context showed none of these.

I created no throwaway repositories.
