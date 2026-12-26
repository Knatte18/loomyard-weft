```yaml
lens: code-affected-set
outcome: reported
```

Task: `code-affected-set` lens, what the diff's changes force outside the lines it touches. I ran no tests.

**List, per change**

| Change | Set found | Covered? |
|---|---|---|
| Built-in type `chore` in every vocabulary | `LoadConfig`, `validateTypeLetters`, `validateLabels`, `notesTypeOrder`, the pick list, and the config and verb tests | Yes |
| | `importNote` and `foldIssue` (`intake.go`) | `foldIssue` is fine; `importNote` is finding 1 |
| | Raddle part check (`raddlecontext.go:76`, `raddleparser/check.go:612`) | No, finding 2 |
| | Hub view type select (`boardforms.go`) | Editing an existing chore works; creating one is finding 3 |
| | Fixtures with a type starting with C (`reportengine` tests) | Not affected: they decode with `ParseBoardTasks`, which has no vocabulary |
| Recurring notes get the `chore` label | `ReadTasks` callers, which have no vocabulary and so see the old label | Triage and tidy judge by `recur`, so fine |
| | `reportengine` label spans | Fine |
| | Expected-revision check, `stampDates`, `checkRecurChanges` | Fine: the loaded side is settled too |
| `FileRecurring` owes the last chosen time | `beamcli/dobbyintake.go`, `dobbyengine/doc.go` | Yes |
| | Seam comment at `dobbyengine/loop.go:309` | No, finding 4 |
| `get` returns `recur_text` and `recur_next` | `boardcli/doc.go`, verb test | Yes |
| | `lym board get` help | No, finding 5 |
| `recur_at` payload key | Upsert usage and help, `UpsertPayloadKeys`, guarded fields, `intakeguard` (with no `recur` it is refused anyway) | Yes |
| New stored fields and `chore` slug reference | Replay table, `renameSlug`, `normalizeTask` | Yes |
| `recurs <period>` text dropped from `--text` | No remaining reader or assertion | Yes |
| Chores group and columns | README, `view.go`, `board.html`, hub view, `docs/hub-view.md`, `docs/overview.md:639` | Yes |
| Triage and tidy texts | Triage spec, tidy stencil, `docs/overview.md:566` and `:3258` | Yes |
| | `docs/overview.md:3114` and `:3141` | No, finding 6 |
| Stencil wording | Tidy stencil keeps its rule and only renames the subject | Yes |
| Ratchet entries removed | `render.go` is 994 lines, `store.go` 920, both under the cap | Yes |
| PATTERN entries | None declared, none describes recurring notes, none edited | Nothing owed |
| Commit message | No departure needs a trailer, and it makes no measured claim | Yes |

**Findings**

1. **LOW, design, `internal/boardengine/intake.go:274-297`.** Importing a GitHub issue labelled `chore` now fails.
   - Before, `chore` was unknown on a default hub, so the import dropped it. An issue labelled `bug` and `chore` imported as a bug.
   - Now it counts as a second type label and is refused as "more than one type label". An issue with `chore` alone passes the type check and is then refused by `checkChoreLabel`, which asks for a `recur` the import cannot set.
   - `chore` is a common GitHub label. Passing `labels` works around it.
   - Fix: have `importNote` drop the label, as it drops unknown ones.
   - Evidence: `intake.go:279-297`, `chore.go:102-113`.

2. **LOW, design, `internal/loomcli/raddlecontext.go:76`.** A raddle part labelled `chore` passes the parts check and fails only at filing.
   - `TypeLabels` is the whole vocabulary, and the check excludes only `sketch`. The board then refuses `chore` on a task.
   - `user` and `dossier` already have the same gap; the diff adds a third label to it.
   - Evidence: `internal/raddleparser/check.go:612`, `chore.go:106-107`.

3. **LOW, design, `internal/hubview/boardforms.go:362`.** The type select offers `chore`, but the form fields I read include no `recur`.
   - Picking it for a new or ordinary note always ends in a refusal to set `recur`, which the page cannot do.
   - Fix: offer `chore` only when the entry already is one.
   - Evidence: `boardforms.go:350-375`, `chore.go:108-110`.

4. **LOW, consistency, `internal/dobbyengine/loop.go:309`.** The seam's comment is stale.
   - It says the board files the task each note "owes the period at now". With `recur_at`, the task may belong to an earlier period, as the test row `Weekly_MissedTimeOfTheWeekBeforeIsMadeUp` shows. The time's location now matters too.
   - The diff updated the twin comment in `beamcli/dobbyintake.go:48` but not this one.

5. **LOW, consistency, `internal/boardcli/cli.go`, the `get` command's help.** The help lists the extra keys of the envelope (`owner_machine`, `members`, `discussed`) but not `recur_text` or `recur_next`.
   - The amended entry asks that `lym board get` return both, and only the package doc names the keys.
   - Evidence: the `lym board get --help` output, `getoutput.go:34-43`.

6. **LOW, consistency, `docs/overview.md:3114` and `:3141`.** Both lists of what triage and a sweep line leave out name a Sketch and a dossier but no chore.
   - The diff added the chore to the matching list in `contracts/specs/beam-triage-spec.md:16`.
   - The omission is older than the diff, and `overview.md:566` states the rule elsewhere.

**Tool calls (4)**

1. `intake.go`, `triageguard.go`, and parts of `boardwrite.go` and `boardforms.go`: label consumers whose bodies my context lacked.
2. Search of docs, specs, stencils and skills for dossier, recur and built-in type lists: my context had only the recur and chore hits.
3. Search of tests and fixtures for C-lettered types, dossier and Sketch assertions, and `reportengine` label use: not in my context.
4. `docs/overview.md` triage passages, `raddlecontext.go`, `TypeLabels` and `Dossier` consumers, line counts, and the PATTERN diff stat: one hop beyond what I had read.

I created no throwaway repository.
