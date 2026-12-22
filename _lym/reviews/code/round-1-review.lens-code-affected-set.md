```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside its own lines.

**Affected set per change**

| Change | Set found | Covered? |
|---|---|---|
| `board-entry-types-spec.md` gains "Paths and waits" | beam-triage-spec, draft-offer stencil, tasks-spec header, `board-policy.md`, `entry-types` Long | yes |
| same | verb Short, SKILL.md pointer, `docs/overview.md:643`, `specs.go` comment | no (F1) |
| same | raddle stencil, which points at `entry-types` | conflicts (F2) |
| same | "by the rule above" in the triage spec's orch section | dangling (F3) |
| `board-policy-notes-spec.md` now covers any entry's labels, waits and body | tasks-spec header, `board-policy.md`, `policy.go` topic text | yes |
| same | `specs.go` comment (F1), intake stencil's own label rule (F4) | no |
| `list` help: root-row text removed, park text added | `text.go`, `verbs_test.go:406-454`, `doc.go` | behaviour, tests and package doc agree; the caller loses the text (F5) |
| `set-deps` help: waits on a note | `dependency.go`, notes-spec `user` rule | wrong for `user` notes (F6) |
| `merge` help: issues carried | `merge.go` `carriedIssues` | yes |
| `queue` help: fast lane | `starts.go`, `startrules.go`, `dobbyengine/doc.go` (seen as grep lines only) | consistent |
| `rename`, `prune`, `labels`, `upsert` recipe, `intake import` help | code, `overview.md:568`, intake stencil step 5 | yes |
| intake spec header now points at `--help` | `list`, `import`, `close` help | yes |
| SKILL.md rewrite | frontmatter, `plugins/ly/skills/INDEX.md:5`, `overview.md:645`, `orch-role.md:302`, `placement-rules.md:26` | yes |
| `cli.go` shrinks | ratchet entry in `filelength_test.go` | lowered to 1442; I did not count the file |
| Declared PATTERN changes | none declared | nothing to land |
| Commit messages | three commits, no trailers needed | `388681a` does not say the root-row text left `list --help` (F5) |

**Findings**

**F1. MEDIUM, consistency, `plugins/ly/skills/board/SKILL.md:18`**
- **Summary:** Texts that describe `lym board entry-types` still say it covers only type, recipe and profile, though it now owns `touches`, overlap and chaining.
- **Effect:** The skill shows a `set-deps` example, but no pointer in it says where the path and wait rules stand. A default `agent` session has no `board-policy` to route it there.
- **Also stale:**
  - the verb's Short (`internal/boardcli/picklists.go`, `entryTypesCmd`)
  - `docs/overview.md:643`
  - the comment on `BoardEntryTypesSpec` (`contracts/specs/specs.go:88-90`)
  - the comment on `BoardPolicyNotesSpec` (`specs.go:101`), which names notes only
- **Evidence:** `contracts/specs/board-entry-types-spec.md:52-59`.

**F2. MEDIUM, consistency, `contracts/specs/board-entry-types-spec.md:58`**
- **Summary:** "Of two tasks that overlap, one waits on the other" has no exception, and it now reaches the raddle agent.
- **Conflict:** The raddle stencil says to leave an edge out when "the overlap is a few lines that merge by hand, or when the other task removes what the part builds on". The same stencil sends its reader to `lym board entry-types`, saying its own rules only add bounds.
- **Why it is new:** The raddle role does not load `ly:board` (`internal/agentconfig/template.yaml`, `raddle`), so it never met the chaining rule before.
- **Evidence:** `contracts/stencils/raddle/raddle-template-agent.md`, Step 3, the "Compare each part's packages" and "`darn` is the recipe" bullets.

**F3. LOW, consistency, `contracts/specs/beam-triage-spec.md`, "The orch" section**
- **Summary:** "overlaps it by the rule above" pointed at the overlap definition this diff deleted from "Releasing a task". Only the no-`touches` case is still above, and the definition now stands in `lym board entry-types`.
- **Evidence:** the diff hunk at `@@ -60,8 +58,7 @@`, and the unchanged "count every still open released task" bullet.

**F4. LOW, consistency, `contracts/stencils/beam/beam-template-intake.md:32`**
- **Summary:** The notes spec now claims to be the one statement of an entry's labels. The intake stencil still states the module-label rule itself, and lacks the spec's clause for an entry that spans the whole tool.
- **Context:** The duplication existed before, between the skill and the stencil. The change description accepts it as "already states its label rule".
- **Evidence:** `contracts/specs/board-policy-notes-spec.md:3-4,11-12`; `pattern/PATTERN-one-job-text.md`, "restates none of them".

**F5. LOW, scope, `internal/boardcli/cli.go`, `listCmd` Long**
- **Summary:** The explanation of the `P0` root row was removed from `list --help` and from the skill. It now stands only in the Go package doc, which a CLI caller does not read.
- **Effect:** `list --text` still prints the row, and the JSON output has none. The skill's first example is `lym board list --text`.
- **Unreported:** The change description does not mention the move. Commit `388681a` says only that the help is kept under the cap.
- **Evidence:** `internal/boardcli/doc.go:44-46`; the row insertion in `listCmd`'s RunE; `internal/boardcli/verbs_test.go:406`.

**F6. LOW, design, `internal/boardcli/cli.go`, `setDepsCmd` Long**
- **Summary:** The new sentence says an entry waiting on a note waits "until the note becomes a task and lands, or is removed". That is false for a `user` note, where closing it done meets the wait.
- **Effect:** The notes spec tells sessions to wait on `user` notes and close them done, so the help contradicts that flow.
- **Evidence:** `internal/boardengine/dependency.go`, the `Dependencies` doc and `metBelow` (`case entry.Kind == KindNote: return isUserStep(entry) && isDone(entry)`); `contracts/specs/board-policy-notes-spec.md`, the `user` bullet.

**Tool calls**
1. Read `docs/overview.md` 540-570 and 636-660, the `specs.go` comments, uses of the overlap definition, `INDEX.md` and the SKILL.md head. My context held only single grep lines of these, or nothing.
2. Searched tests for assertions on the changed texts, and docs and role texts for descriptions of the skill. My context had no search of the test files for these strings.

I created no throwaway repository.
