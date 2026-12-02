```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points in `_lym/discussion/decision-record.md`.

**Decisions.** These are the goal points under `## Goal`. The record has no `Added after Discussion` entries.
- **G1** — `lym board get &lt;project&gt;` prints the project's members, each with handle, slug, kind and status, open apart from done (decision-record.md:17).
- **G2** — `lym board list --project &lt;slug&gt;` keeps only that project's entries, in `--text` and JSON (decision-record.md:18).
- **G3** — `lym board list --text` shows each entry's project (decision-record.md:19).
- **G4** — A verb that removes a project refuses while the project has open members, and names them (decision-record.md:20).

**Changes → decision**
- **C1** — `get` gets a `members` envelope. Built by `projectMember`, `projectMembers` and `splitMembers`, the `outputGetTask` members parameter, the get help text and the boardcli doc.go line. Traces to **G1**.
- **C2** — `Board.ListMembersBrief` (board.go:498-524), the `list --project` flag, branch and help, the root row left out under `--project`, and the doc lines in both packages. Traces to **G2**. Its `--project root` mode, which lists the entries under no project, traces to no goal point (see finding 1).
- **C3** — The `BriefTask.Project` field and its `ListTasksBrief` assignment, `projectText`, the project column in `RenderCompact`, and the help and doc wording. Traces to **G3**. The new `project` key in the `list` and `find` JSON is forced by C3, since the column and the `--project` filter read the field.
- **C4** — `checkRemovedProject` and its loop in `checkProjectRules` (project.go:46-74), the remove help text, and the engine and CLI doc lines. Traces to **G4**.
- **C5** — `stepProjectMembers`, its registration in `TestCLI`, and `TestProjectMembers`. Forced: they test C1–C4.
- **C6** — Commit 5c82082bf only re-wraps comments in project.go and project_test.go on lines this range adds. Forced by C4 and C5.

**Decision → changes**
- G1 → C1.
- G2 → C2.
- G3 → C3.
- G4 → C4, but only for writes that drop the project's slug (finding 2).

**Findings**

1. **LOW · scope** · internal/boardcli/cli.go:1091-1092, internal/boardengine/board.go:509-510
   `--project root`, which lists the entries under no project, is a filter mode no goal point asks for.
   G2 asks only that `--project &lt;slug&gt;` keep "the entries in that project" (decision-record.md:18), and no `Pattern-Departure:` trailer covers it (`git log` of the range).
   The commit message and summary.md describe it as a feature, not as something another change forces.

2. **LOW · scope** · internal/boardengine/project.go:46-53
   G4 is built only for a write that drops a project's slug.
   An upsert that changes a project's `kind` to `task` or `note` also stops it being a project, and it does not reach the refusal:
   - the loop skips any slug still in `afterBySlug`;
   - `checkProjectField` runs only for entries whose `project` field changed (project.go:32);
   - `kind` is an upsertable key (store.go:631).

   The open members are then left naming a non-project. The decision record asks for refusal by "a verb that removes a project" (decision-record.md:20).

Tool calls:
- `git show --stat` of 5c82082bf and `git diff --stat` over the range. My context did not list which files the second commit touched.

I created no throwaway repositories.
