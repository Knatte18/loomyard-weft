---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/project.go:46
    summary: A project whose kind an upsert changes away from project skips the open-member refusal, leaving its open members naming a non-project
    fix: "In checkProjectRules' removal loop (project.go:46-53), judge a loaded project as removed when its slug is absent from afterBySlug or its entry there is no longer KindProject: skip only when project.Kind != KindProject, or when afterBySlug holds the slug with Kind == KindProject. In checkRemovedProject's refusal, end the way forward with \"then remove the project or change its kind\" so it fits both writes, and extend the remove help line (internal/boardcli/cli.go:940) and the internal/boardengine/doc.go line on removal to say a kind change away from project is judged the same way. Add one row to TestProjectMembers (internal/boardengine/project_test.go): UpsertTask({\"slug\":\"p1\",\"kind\":\"task\"}) on newMembershipBoard is refused naming m, p2 and paired. Unverified: that no other write rule refuses that kind change first; if one does, give the row the kind change of a project whose members are open but which no other rule touches."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/board.go:502
    summary: ListMembersBrief drops every os.Stat error but not-exist, so an unreadable board reads as empty and a real project is refused as naming no project
    fix: "In ListMembersBrief (board.go:502-507), start from the empty store only when os.Stat(b.boardPath) reports os.IsNotExist, and otherwise call b.loadStore() and return its error, as ListTasksBrief (board.go:483-490) does. For example: store := NewStore(\"\"); if _, statErr := os.Stat(b.boardPath); !os.IsNotExist(statErr) { loadedStore, err := b.loadStore(); if err != nil { return nil, err }; store = loadedStore }."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/board.go:509
    summary: An entry whose project names an entry that is gone or no project, such as a done member of a removed project, is listed by no --project value
    fix: "In ListMembersBrief, for project == RootSubject keep every brief whose Project is empty or names no project entry of the store (build the set of slugs of KindProject entries from store.Tasks() and test brief.Project against it); a named project keeps the exact match it has now. Update the doc comment (board.go:498-500), the list help line \"--project root keeps the entries under no project\" (internal/boardcli/cli.go:1092), the --project flag text (cli.go:1144) and the internal/boardengine/doc.go and internal/boardcli/doc.go lines to say root also keeps an entry whose project names no project on the board. Add a row to TestProjectMembers' listed table on a board where p1 was removed after its members were marked done, or extend RemovalWaitsForEveryMemberToBeDone to assert that ListMembersBrief(RootSubject, nil) then lists m, p2 and paired."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:33
    summary: The engine doc and the change description say a merge removing a project is refused only for members not done, but merge's older check refuses done members too
    fix: "Reword internal/boardengine/doc.go:33-34 so it names remove alone: a remove of a project is refused while an entry it leaves, not done, names the project, and the refusal names each such member; add that a merge whose remove_slugs names a project is refused while any surviving entry, done or not, names it. In _lym/landing/summary.md under What changes, replace the sentence saying remove and a merge both meet the rule with one saying remove meets it, and a merge meets the stricter refusal it already had, which counts done members too."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:170
    summary: The board skill agents read still teaches list and get without --project, the project column or get's members, the gap the task's Seen section names
    fix: "In plugins/ly/skills/board/SKILL.md, in the list paragraph at lines 170-175, add that --text shows each entry's project as project <slug>, that --project <slug> keeps only that project's members (root the entries under no project), and that get on a project carries members, open apart from done; add `lym board list --text --project my-project` to the example block at lines 177-182."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/boardcli/verbs_test.go:305
    summary: The CLI step's refusal check for list --project outside duplicates TestProjectMembers' Refused_a row on the same refusal
    fix: "Delete the list --project outside refusal assertion (internal/boardcli/verbs_test.go:305-307) from stepProjectMembers, and drop \"and refuses a slug that names no project\" from its doc comment (verbs_test.go:266); TestProjectMembers' Refused_ghost and Refused_a rows (internal/boardengine/project_test.go) keep the refusal pinned at tier 0."
---

### [MEDIUM] A kind change takes a project off the board past the open-member refusal

**Location:** internal/boardengine/project.go:46

**Issue:** The removal loop skips every loaded project whose slug is still in `afterBySlug` (project.go:47).
`kind` is an upsertable key (store.go:631), and `checkProjectField` judges a member only when its own `project` field changes (project.go:32).
So `lym board upsert '{"slug":"p1","kind":"task"}'` on a project with open members passes, and the members are left naming a non-project.
`list --project p1` then refuses p1, and `--project root` does not list them, so they drop out of every answer this task builds.
The goal asks that a verb removing a project refuse while it has open members; a kind change removes the project as surely as `remove` does.
Both the correctness and the scope lens raised this; it is kept once.

### [LOW] An unreadable board directory reads as empty in ListMembersBrief

**Location:** internal/boardengine/board.go:502

**Issue:** `if _, err := os.Stat(b.boardPath); err == nil` loads the store only on a clean stat.
Any other stat error, such as permission denied, leaves the empty store, so `root` answers `[]` and a real project is refused as naming no project.
`ListTasksBrief` (board.go:483) skips only on not-exist and surfaces every other error through `loadStore`.

### [LOW] Entries naming a removed project fall out of every --project listing

**Location:** internal/boardengine/board.go:509

**Issue:** `--project root` keeps only entries with an empty `project`, and a slug that names no project is refused.
The diff's own removal rule lets a done member keep its `project` field when the project is removed (project.go:59-63), so that member is listed by no `--project` value.
The task exists because members went unseen; the filter should not leave a class of entries unreachable.

### [LOW] The engine doc and the change description misstate merge's refusal

**Location:** internal/boardengine/doc.go:33

**Issue:** The doc says any other write removing a project is refused while an entry it leaves, not done, names it, and summary.md says a merge meets the new rule.
A merge's `remove_slugs` meets the older `checkRemovedProjectsUnnamed` first (store.go:1257-1273, run inside `Store.MergeTasks`), which refuses done members too, so the new rule never decides a merge.

### [LOW] The board skill does not teach the new verbs

**Location:** plugins/ly/skills/board/SKILL.md:170

**Issue:** The agent-facing board manual lists `list`, `list --text` and `get` without `--project`, the project column or `members`.
The Seen section blames the orch's wrong "empty project" call on there being no verb it knew to use; agents learn the board verbs from this skill, so the fix is not reachable to them until it says so.

### [LOW] A refusal is pinned twice across the engine and CLI tests

**Location:** internal/boardcli/verbs_test.go:305

**Issue:** `stepProjectMembers` asserts the "names no project" refusal of `list --project outside`, the same refusal `TestProjectMembers`' `Refused_a` row pins on a task slug at tier 0.
The CLI step's remove check stays: it drives the refusal and the pass with a done member as one broad flow through the verb.

## Rejected

- `--project root` as unrequested scope (code-scope lens): `root` is the slug the `--text` listing already prints for the root project's P0 row, so `--project root` is `--project <slug>` for that project and traces to the goal's `--project` point.
- The engine's `Listed_AProjectsMembers` and `Listed_TheRootsMembers` rows as duplicates of the CLI step's list checks (code-tests lens): the engine rows are the cheap tier-0 corners, including beam- and run-held projects the CLI fixture lacks, and the CLI step drives the verb's flow and README order; only the refusal duplicate is kept, as F6.
- The removal refusal pinned in both layers (code-tests lens): the CLI step's remove check is the broad flow through the verb, and the engine test pins the refusal's message and the done-member pass on a richer fixture.

Focus answers, each driven:
`checkRemovedProject` is reached by every write running `checkProjectRules`, and a rename keeps the project under its new slug through `renameSlug`, but a kind change slips past (F1).
`isDone` is `IsDoneStatus(t.Status)`, so `get`'s split and the refusal agree.
`ListMembersBrief` answers correctly for no board directory, `root`, an unknown slug, a non-project and labels, and keeps README order through `Store.ListTasksBrief`, bar F2 and F3.
`get` passes the resolved slug, so a handle or ID reaches the right members, an empty project prints empty arrays, and non-projects and the null result carry no `members` key.
`list --text` leaves the root row out under `--project`, and the project column pads blank for rows under no project and drops out when no row has one.
