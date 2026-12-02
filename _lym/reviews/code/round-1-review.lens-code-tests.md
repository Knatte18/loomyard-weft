```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I named the test that would fail if it broke.

**Per behaviour, the test that pins it**

1. **`get &lt;project&gt;` carries `members`, open apart from done, each with handle, slug, kind and status, in README order.**
   `stepProjectMembers` (`internal/boardcli/verbs_test.go:287-294`) checks the open slugs and kinds in order, that every open member has a handle, and that the done member has status `done`.
2. **`get` on a non-project has no `members` key.**
   `stepProjectMembers` (`verbs_test.go:295-297`, `get outside`).
3. **`get` on an absent entry has no `members` key.**
   No test, but the call site passes a literal `nil` (`cli.go:1060`). Not critical, so no finding.
4. **An empty project prints `{"open":[],"done":[]}`.**
   No CLI test. The engine side, an empty slice, is pinned by `TestProjectMembers/Listed_AProjectWithNoMembers` (`project_test.go`, the `pd` row). Not critical, so no finding.
5. **`list --project &lt;slug&gt;` keeps that project's members, open and done, in README order (JSON).**
   `stepProjectMembers` (`verbs_test.go:299-301`) and `TestProjectMembers/Listed_AProjectsMembers`. The engine rows sort the slugs, so README order is pinned only by the CLI step.
6. **`--project root` keeps the entries under no project.**
   `stepProjectMembers` (`verbs_test.go:302-304`) and `TestProjectMembers/Listed_TheRootsMembers`.
7. **A slug that is unknown or not a project is refused.**
   `TestProjectMembers/Refused_ghost` and `Refused_a`, and `stepProjectMembers` (`verbs_test.go:305-307`).
8. **`--project` with `--label`, and `ListMembersBrief` with no board directory.**
   No test. Neither is critical: the label check is the existing `checkFilterLabels`. No finding.
9. **`list --text --project` leaves out the root row and shows the project column.**
   `stepProjectMembers` (`verbs_test.go:309-318`). The four-line count fails if a root row appears, and each row must contain `project proj`.
10. **The `--text` project column is blank for an entry under no project.**
    `stepProjectMembers` (`verbs_test.go:319-324`).
11. **The `--text` project column is left out when no entry has a project.**
    No test. This is layout of human-read output, so no finding.
12. **`BriefTask.Project` is serialized as JSON key `project`, absent when empty.**
    No test asserts the key. The filters read the Go field, not the JSON. Not critical, so no finding.
13. **Removing a project is refused while a member is not done, and the refusal names each such member.**
    `TestProjectMembers/RemovalWaitsForEveryMemberToBeDone` (`project_test.go`, with its `want` substrings) and `stepProjectMembers` (`verbs_test.go:326-329`).
14. **A done member does not hold the removal back.**
    `RemovalWaitsForEveryMemberToBeDone` (`RemoveTask(p1)` passes once every member is done). `stepProjectMembers` (`verbs_test.go:330-332`) also removes `proj` while the done `landed` still names it.
15. **A kind change of a project, or a merge removal under the new rule.**
    No new test. The merge path meets the existing `checkRemovedProjectsUnnamed` first. The kind-change bypass is a correctness question for the other lenses.

**Findings**

- **LOW, consistency, `internal/boardengine/project_test.go` (`TestProjectMembers`): two refusals are each tested twice.**
  - The not-a-project refusal is pinned by `Refused_a`/`Refused_ghost` and again by the CLI's `list --project outside` row (`verbs_test.go:305-307`).
  - The removal refusal is pinned by `RemovalWaitsForEveryMemberToBeDone` and again by the CLI step's `remove proj` check (`verbs_test.go:326-332`), which also covers the done-member pass.
  - The listing rows `Listed_AProjectsMembers` and `Listed_TheRootsMembers` repeat the CLI's `list --project proj` and `list --project root` checks (`verbs_test.go:299-304`). The CLI step is the stricter of the two, since it also checks order.
  - Only `Listed_AProjectWithNoMembers` and the run-held and beam-held fixture members add engine-only coverage.
  - Fix: fold the empty-project case into the CLI step, or keep it as the one engine row, and drop the other engine rows that duplicate it.

I found no uncovered behaviour that broke before or guards critical state. The removal refusal, which guards record state, is covered.

Tool calls: none. I created no throwaway repositories.
