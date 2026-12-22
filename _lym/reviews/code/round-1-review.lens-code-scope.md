```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the committed diff to the board entry's Goal points.

**Decisions** (the record's `## Goal`; it has no `Added after Discussion` entries)

- G1: move the policy out of the skill to the specs, and delete what is stated elsewhere.
- G2: move the rare detail out; what a caller needs before the call goes to `--help`.
- G3: the remaining skill holds kinds, handles and labels in short, one example per common verb, and pointers.
- G4: check the agents that load `ly:board` without `board-policy`.
- L1: lose no rule, and list each removed rule in the change description.
- L2: change no behaviour of `lym board`.
- L3: state each rule in one place, with no list of wrong examples.
- L4: set no length target.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `SKILL.md` rewrite | G1, G2, G3, L4 |
| `SKILL.md` "print the rules of that step" pointer | G3, G4 |
| `board-policy-notes-spec.md`: labels, waits, body layout, header | G1 |
| `board-entry-types-spec.md`: motif and raddle task text, `Paths and waits`, header | G1; one bullet goes further, see finding 1 |
| `board-policy-tasks-spec.md` header, `board-policy.md` routing lines, `policy.go` topic text, `entry-types` help | forced by G1 |
| `beam-triage-spec.md` and `autonomy-kind-draft-offer.md`: overlap definition replaced by a pointer | L3, forced by G1 |
| `board-intake-spec.md` header | forced by G2 |
| `--help` additions: `rename`, `prune`, `queue`, `list` park keys, `merge` issues, `set-deps`, `labels`, `intake import` tent case | G2 |
| `upsert` help, `recipe` default wording | G2 |
| `intake import` help, vetting sentence reworded | forced by the Long cap |
| `list` help: P0-row text moved to `doc.go` | forced by the Long cap, but works against G2 and L1, see finding 2 |
| `filelength_test.go` ratchet 1444 to 1442 | forced by PATTERN-file-length |

**Decisions to changes**

- G1, G2 and G3: built, by the rows above.
- G4: built by the skill's pointer and the description's `Design decisions`. The intake prompt already names `lym board policy notes` and `lym board intake rules`.
- L1: built by `_lym/landing/summary.md`, with the gaps in findings 2 and 3.
- L2: holds. No hunk changes executable logic, only help strings, topic text and comments.
- L3 and L4: hold.

**Findings**

1. **MEDIUM, scope.** `contracts/specs/board-entry-types-spec.md`, `Paths and waits`, third bullet.
   - **Summary:** "Of two tasks that overlap, one waits on the other through `depends_on`" is wider than the rule it replaces. The entry asks to move rules, not to add one.
   - **Evidence, old rule:** the base skill told a session to chain the tasks the `notice` names. The notice covers only pairs that wait on a shared dependency (`internal/boardengine/siblings.go`, `addedSiblings`; `internal/boardcli/touches.go:23-44`). The old skill otherwise only said to check other tasks waiting on the same entry.
   - **Evidence, new rule:** it binds every overlapping pair on the board, for every session that makes or changes a task. `beam-triage-spec.md` `Releasing a task` limits the triage agent's waits to tasks released since the line was sent, and tells it to set no `depends_on` on a task it leaves a draft.
   - **Fix:** limit the bullet to what the skill said, or to the cases the notice, triage and the draft offer already cover.

2. **LOW, scope.** `internal/boardcli/cli.go`, `list` Long (removed lines), and `internal/boardcli/doc.go:44-46`.
   - **Summary:** the prime's `P0` row in `list --text`, and its absence from the JSON `tasks`, is now stated in neither the skill nor any `--help`. The change description does not list the removal.
   - **Evidence:** the base skill said "`lym board list --text` shows the prime as the root project's `P0` row". The base `list` help said the same (base `cli.go:1010`). At HEAD only the Go package doc says it, which a caller never sees. A search for `P0` in `contracts`, `plugins` and `internal/heddleengine` markdown found nothing.
   - The description's "Deleted, since `--help` already says it" covers "the listing's columns, sort and project filter", which is not true of this row.
   - **Fix:** put one short clause back in `list --help` within the cap, or list the removal with its reason.

3. **LOW, scope.** `_lym/landing/summary.md`, `Where each rule went`.
   - **Summary:** one removed rule is missing from the list L1 requires: "The task that builds it documents the result in the repository".
   - **Evidence:** the base skill's `Writing a body` section held it. The description lists only its neighbours, the body holding the unbuilt design and the run never rewriting its own entry. `darn-fragment-docs-and-commits.md` item 4 covers the docs duty for darn writers, so this is an unlisted removal, not a lost rule.
   - **Fix:** add the line, naming where the duty stands.

**Tool calls**

1. Read `darn-fragment-docs-and-commits.md`, searched the stencils, specs and orch role for the "documents the result" rule, and searched `internal/boardengine/intake.go` for the local-paths note. My context held none of them.
2. Searched the orch role and glossary for Sketch text, the base `cli.go` for the P0-row help, and the shipped markdown for `P0`. My context lacked the base line number and any other statement of the row.

I created no throwaway repository.
