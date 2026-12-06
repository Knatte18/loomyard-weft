---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/orchcli/rolerequests.go:26
    summary: "statusAbandoned declares in orchcli a board status that boardengine already spells as a bare literal in siblings.go:84, so the name has two homes, against PATTERN-code-conventions' named-constants rule"
    fix: "Declare `StatusAbandoned = \"abandoned\"` once in package boardengine, beside `StatusDraft` in internal/boardengine/draft.go, with a doc comment naming it the status of an entry given up for good. Replace the literal `\"abandoned\"` in internal/boardengine/siblings.go:84 with `StatusAbandoned`. In internal/orchcli/rolerequests.go delete the `statusAbandoned` const and its comment, and compare against `boardengine.StatusAbandoned` in `mayStillSendMail`. In internal/orchcli/rolerequests_test.go the AbandonedTask row takes `status(boardengine.StatusAbandoned)`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/role-run-calls.md:156
    summary: Standing orch prohibitions moved behind the role-run-calls.md pointer, whose trigger is settling an escalation or changing a run's course, so an orch at start no longer reads that it runs no test suite, never edits a task pair's worktrees, or must copy the gate rule into a non-fork agent's brief
    fix: "Move these lines out of role-run-calls.md's Fixing a run section back into orch-role.md's Working rules list, as bullets kept word for word: 'Never edit or commit in either worktree of a task pair, `_lym/plan` and the decision record included.' (role-run-calls.md:129), and the four lines 'You run no test suite yourself, neither `lym gate test` nor a reproduction run.' through 'The copy includes the timeout value, since only a fork inherits that prompt.' (role-run-calls.md:156-159). Delete them from role-run-calls.md so each rule lives in one file."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/rolerequests.go:106
    summary: The released-task filter picks the orch a run mails by boardengine.ParentBeam over the board's current project links, while a run's mail goes to the parent hubgeom.ParentOf reads from the pair's origin record first, so a running task moved to another project, or one whose beam project was marked done, mails an orch whose role dropped the pointer and is caught only by the fallback line
    fix: "In releasedRunSettings, decide a task's parent through the origin record when one exists: pass a parent function into releasedRunSettings (the slug to the parent beam, \"\" for the prime), built in releasedRunSettingsAt as `func(slug string) (string, error) { return hubgeom.ParentOf(prime, slug) }`, and keep `boardengine.ParentBeam(tasks, slug)` as the function the test table passes. An error from it returns the error, which turns every request on. Unverified: whether ParentOf's fabricengine.List runs git and its cost for every released task at each render; when it spawns git, call it only for a task whose status is not nil, since a queued task has no origin record yet."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/rolerequests.go#roleRequests
    summary: keyOn reads the request keys through the orch worktree's full lookup, local override layer included, but a task's pair never inherits that layer, so a local false over a tracked true drops a pointer that a run's mail still needs, a drop settablePerTask used to prevent
    fix: "site not found — In roleRequests, read the request keys through a lookup that stacks the orch worktree's tracked layers and skips its anchor's local override file, so the value matches what a task pair forked from the worktree reads. Unverified: which configengine.Dirs field, or which configreg lookup, drops the local layer alone while keeping a per-worktree module's tracked worktree file; when none does, a local layer setting a request key false reads that key as on."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-run-calls.md:160
    summary: Two moved cross-references no longer name the file they point into. role-run-calls.md:160 says 'the run loop', which is in orch-role.md, and role-cold-agents.md:22 says 'your Releasing notes pass', which is in role-autonomy.md. The change description claims every moved reference now names its file.
    fix: "In contracts/orchrole/role-run-calls.md:160 change 'released as the run loop and `role-autonomy.md` say' to 'released as the role's run loop and `role-autonomy.md` say'. In contracts/orchrole/role-cold-agents.md:22 change 'your Releasing notes pass sets' to 'your Releasing notes pass in `role-autonomy.md` sets'."
---

### [BLOCKING] A board status declared outside the board package, beside a bare literal

**Location:** internal/orchcli/rolerequests.go:26

**Issue:** `statusAbandoned` is the board's status for an entry given up for good.
`boardengine` declares the board's other statuses, `StatusDraft` and `StatusDone`, and already spells this one as the literal `"abandoned"` in `siblings.go:84`.
The diff adds a second home for the same name in `orchcli`.
PATTERN-code-conventions' rule is one named constant, declared once and referenced everywhere, never a repeated literal.
Its debt clause also forbids adding another declaration beside an existing literal.

### [MEDIUM] Standing prohibitions now sit behind an event pointer

**Location:** contracts/orchrole/role-run-calls.md:156

**Issue:** The role points to `role-run-calls.md` "before you settle an escalation from a run or answer a run agent's question, and before you change a run's course".
Fixing a run moved there whole, so these rules moved too, though none of them depends on a run event:
- "You run no test suite yourself, neither `lym gate test` nor a reproduction run";
- the rule that a non-fork agent's brief copies the gate rule with its timeout;
- "Never edit or commit in either worktree of a task pair".

Before the diff, the orch read them at every start.
Now an orch asked by the operator to check a test, to spawn an agent that runs the gate, or to patch a run's worktree meets no trigger to read them.
Working rules covers the prime worktree only, so nothing replaces them.
The goal asks to move sections an orch rarely needs at start, and these rules apply at any time.

### [LOW] The parent filter reads the board, not the run's recorded parent

**Location:** internal/orchcli/rolerequests.go:106

**Issue:** `hubgeom.ParentOf` decides a run's parent orch from the pair's origin record, and falls back to `boardengine.ParentBeam` only when no record exists.
PATTERN-config-layers says this outright: a task moved to another project reads the new chain, while ParentOf still lands it on its recorded parent.
`ParentBeam` also skips done projects.
The orch that receives a moved run's request mail therefore renders without that mail's pointer.
The fallback line limits the harm, so this is LOW.

### [LOW] The orch's local override layer can switch off a pointer a run still needs

**Location:** internal/orchcli/rolerequests.go#roleRequests

**Issue:** The request keys are `CategoryNone`, so the local override layer may hold them, and `ConfigDirs` stacks the orch anchor's local file into the lookup.
Seed-Child rewrites a pair's local layer to the task's run settings, so a run never sees the orch worktree's local value.
A local `false` over a tracked `true` therefore drops the pointer while runs keep sending the mail.
Before the diff, `settablePerTask` kept the pointer on.
The fallback line covers the mail, so this is LOW.

### [LOW] Two moved cross-references lost their file

**Location:** contracts/orchrole/role-run-calls.md:160

**Issue:** The other moved references say "the role's …" or name the file their section lives in, as the change description claims all of them do.
`role-run-calls.md:160` ("the run loop") and `role-cold-agents.md:22` ("your Releasing notes pass") each name a section of another file without naming that file.

## Rejected

- The `prompt_test.go` assertion on "that no line above names" (focus item 8): it pins whether the `request_unpointed` condition renders, the same way the test's existing checks pin each file name, and it does not pin the line's wording. It is no static-prose assertion.
- The new table test (focus item 8): its rows each pin a distinct case of the filter, with literal expectations, and no existing test covers them, so it is neither redundant nor tautological.
- The `request_unpointed` condition as unrequested scope: the goal's per-release pointers make it necessary, since a task released after the render would otherwise send mail no line names.
- Merge danger `two-way` with blast radius `orchrole`: the diff only reads the board and the run profiles and changes no record or config meaning. A failed read turns every pointer on, so what can break is the orch role's text.
- Moved-text completeness (focus items 5 and 6): every moved section of `orch-role.md` and `role-autonomy.md` is in exactly one new file, word for word apart from its cross-references. `role-autonomy.md` keeps its `{{.autonomy_table}}` marker and its settlement-table seat rows, and each moved section has a pointer. F2 covers the one placement gap.
- The size figures in the change description: the raw sizes 37,027 to 23,825 and 20,662 to 16,630 bytes match `wc -c` of the base and head sources.
