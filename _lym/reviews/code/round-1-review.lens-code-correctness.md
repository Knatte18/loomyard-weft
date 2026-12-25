```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions and branches the diff changes.

**Function and branch list**

| Function or branch | Case run | Result |
|---|---|---|
| `hubRunSlug` | `""`, `ly:weaver` (no slug), `ly:RELAY`, `ly:x:orch-2`, `ab:home-task:weaver`, empty `hubShortname` | Each gives `""`. `Parse` refuses upper-case program names, and no parsed shortname equals `""`. Correct. |
| `hubRunSlug` | `ly:home-task:weaver` | `home-task`. Correct. |
| `stampFiledBy` | A run agent adds a note; another hub; an edit of an existing note | Stamps the same slug as the former `TaskSlug` call, and only on new notes. Correct. |
| `openProjectOfRun` | The run's entry is absent | Zero `Task`, so `entries[""]` is not found and the result is `""`. Correct. |
| `openProjectOfRun` | A task with no project; a project that is done, missing or of another kind | `""`. Correct. |
| `openProjectOfRun` | A beam at `Beam-Await` | `RunHolds` is false, so it returns the beam. Correct. |
| `openProjectOfRun` | A beam at `Finalize` | `RunHolds` is true, so it returns `""`. See finding 1. |
| `placeRunNotes`, payload keys | `project` absent, `""`, `null`, `"other"` | An absent key places the note. `null` decodes to `""` and counts as named, so the note stays in the root. `"other"` is kept. Correct. |
| `placeRunNotes`, slug match | A missing, empty or non-string slug | `fn` has already returned an error, so it is not reached. `NewTask` stores the payload's slug unchanged, so the two keys never differ. Correct. |
| `placeRunNotes`, batch with a repeated slug | One element names a project, the other does not | Any element that has the key counts as naming one. The merged entry keeps that value. Correct. |
| `placeRunNotes`, new task or action | `kind: task` | Skipped; the creation guard still refuses it. Correct. |
| `placeRunNotes`, triage strand | A create write or a skip write | Touches existing slugs only, so nothing is placed. A new note is refused by its guard as before. Correct. |
| `placeRunNotes`, intake strand | `ly:intake`, which runs in the prime | No slug, so nothing is placed, and `judgeIntakeAdd` does not trip on a project. Correct. |
| `writeReporting`, `fn` fails | A bad label | Returns before placement; nothing is saved. Correct. |
| `writeReporting`, a later check or the save fails | `checkRenders` refuses | Returns an empty report, so no notice claims a placement. Correct. |
| `writeReporting`, no payloads | `SetDeps`, `PromoteTo`, `FileFrontTask` | They add no note, so nothing is placed. Correct. |
| `writeReporting`, `noWrite` | Promoting an entry that is already a task | No new entry, so the store is unchanged. Correct. |
| Placement against `checkProjectRules` | A placed note | The rules run after `fn` on the placed store. The done, held, missing and wrong-kind refusals are all excluded beforehand. Correct. |
| Returned `Task` | `UpsertTaskReporting`, `MergeTasks` | The write section re-reads the entry by slug, so the project shows. Correct. |
| `MergeTasks` | Removes an entry that has a project | The carried project is non-empty, so the note is left alone and gets no notice. Correct. |
| `MergeTasks` | Removes the run's own project | The entries are read after the write, so the project is not found and the note goes to the root. Correct. |
| Notice text | Slug `finding` | Valid shell and JSON. The note is then an existing entry, so the edit passes the guards and is not placed again. Correct. |
| CLI `joinNotices`, three verbs | An empty `ProjectNotice` | Dropped as empty. Correct. |

**Findings**

1. **MEDIUM, `design`, `internal/boardengine/noteproject.go#openProjectOfRun`.** While a beam's own run stands at `Finalize`, a note its agents file with no project goes to the root, and nothing says so.
   - **Case:** strand `ly:<beam>:<fixer role>`, beam status `running · Finalize`, payload with no `project`. `openProjectOfRun` returns `""`, `placeRunNotes` returns `""`, and the answer carries no notice.
   - **Against the record:** it says a run on a beam's own entry gives its notes that beam's project, and it lists only a done or gone project as an exception. `Finalize` is the pawl row that runs merge fixers. The new fragment text also tells those agents, without condition, that the note goes "into the beam on the beam's own run".
   - **Limit on the fix:** `checkProjectField` refuses a new member of a held project, so placing the note without changing that rule would refuse the whole write. The smallest sound fix is a notice saying that the note stayed in the root and why, plus the exception in the fragment.
   - **Evidence:** `internal/boardengine/noteproject.go:55`, `internal/boardengine/runlock.go:55` and `:64-70`, `internal/boardengine/project.go:129-130`, `contracts/recipes/pawl-recipe.yaml` (its "hold boundary" comment and the `Finalize` row), `contracts/stencils/loom/loom-fragment-run-limits.md:24`.

I found no swallowed error and no state left inconsistent on a failure path.

**Tool calls (4)**
- `internal/boardengine/task.go`, `NewTask`, `ApplyPatch` and the slug rules: my context had only their line numbers, and I needed the handling of `null` and of slugs.
- `internal/boardengine/triageguard.go` and the intake role's naming: neither was in the manifest, and both guards judge the store after placement.
- A search for the files that name `Beam-Await`: I needed the beam run's row list. The output was cut off.
- `contracts/recipes/pawl-recipe.yaml`: found by that search; it shows which rows hold the beam.

I created no throwaway repository.
