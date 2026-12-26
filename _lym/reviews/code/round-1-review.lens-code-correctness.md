```yaml
lens: code-correctness
outcome: reported
```

Restated task: code-correctness lens, burler Code-Review round 1 of `groundwork-dossier`, range `ebf2973c..HEAD`. I traced everything by reading and executed nothing.

**Functions and branches**

`internal/boardengine`
- `MakeDossier`, absent entry or done entry: refused with `ErrDossierRefused`, nothing saved. Correct.
- `MakeDossier`, already a dossier with the same body: `noWrite`. With a changed body: rewritten. Correct.
- `MakeDossier`, `validateWrite` fails: refused and nothing saved, but it shares the sentinel with absent and done. See finding 5.
- `endsAsDossier`, run-held task to dossier: passes the run lock. A changed title or a kept status is still refused. Correct.
- `IsDossier`, nil labels or a non-note kind: false. Correct.
- `checkDossierLabel`, a task or project carrying the label: refused. Correct.
- `checkDossierLabel`, a dossier upserted to `kind: task` with the label replaced: accepted. **Not correct**, finding 1.
- `withBuiltInType`, `dossier` already listed in `board.yaml`: not doubled. Correct.
- `checkRecur`, a recurring dossier: refused. Correct.
- `writeRunStatus`, a later row's status on a dossier: nothing written. Correct.
- `ClaimRunStart` on a dossier: nothing written, yet `claimed` is true. **Not correct**, finding 2.
- Dependency on a dossier, open: waits, correct. Closed done: still waits, which contradicts the doc, finding 3.

`internal/loomshed`, `internal/loomcli`, `internal/shedrecipe`
- `dossierFile.Call`, missing or blank report: halts. Correct.
- `dossierFile.Call`, read error other than not-exist: returned. Correct.
- `dossierFile.Call`, changed paths present: halts. Correct.
- `dossierFile.Call`, `ErrDossierRefused`: halts. Correct outcome, but see finding 5 on its text.
- `dossierFile.Call`, another board error or a cancellation: returned. Correct.
- `dossierFile.Call`, re-run after a crash following the board write: same report, no second write. Correct.
- Entry gates, `darn.dossier` true: `Dossier-File` runs, `PR-Review` and `Finalize` are skipped, and the run ends done. Not true: the reverse. Correct.
- Red-first gate, groundwork run of a `bug` entry with an empty diff: holds. **Not correct**, finding 4.
- `startRunPusher`: moved unchanged. Correct.

`internal/darnengine`
- `DarnTable` and `reportPassage`, neither key, `report_dir` alone, `dossier` alone, or both: each gives the expected passage. Key on with an empty `DossierPath`: refused. Correct.
- Respawned Darn-Write with a stale `dossier.md`: archived before the seats run. Correct.

`internal/dobbyengine`, `internal/autonomyengine`, `internal/fabriccli`
- `rememberRuns`, landed dossier, with `beam.land_notice` off or an empty landing: the dossier line is owed. Correct.
- Triage, sweep, `StartLeavesOut` and tidy `skipReason`, given a dossier: left out. Correct.
- `roleguard`, `groundwork` profile: admitted. Correct.

`internal/viewcli`
- The new `dossier` record when the file is missing: not settled. My search for the `single` helper matched nothing.

**Findings**

1. **MEDIUM, `design`**, `internal/boardengine/dossier.go`, `checkDossierLabel`: a dossier can be turned into a task by replacing its label in the same write.
   - Case: upsert `{"slug": D, "kind": "task", "labels": ["bug"]}`. The check sees no `dossier` label on the incoming entry and returns nil.
   - `validateLabels` holds the prior entry and passes it only to `checkSketchLabel`.
   - This contradicts the type's own doc, "never made a task", and `doc.go`'s statement that such a write is refused.
   - Evidence: `internal/boardengine/dossier.go:74-79`; `internal/boardengine/labels.go:44` and the end of that function; `internal/boardengine/doc.go`, about l.633.

2. **MEDIUM, `design`**, `internal/boardengine/board.go`, `ClaimRunStart`: starting a dossier's slug is reported as claimed, though nothing is written.
   - `claimed` starts true, and `writeRunStatus` returns `noWrite` for a dossier before it calls `admits`.
   - The start guard does not catch it earlier. `Unreleased` looks only for draft status, and neither the guard's documented refusals nor a grep of `internal/battencli` shows a check for a note.
   - So once the ended pair is gone, `lym batten run <dossier>` can start a run on an entry that "never runs", with no run status on the board. I traced this through the claim, not through the later rows.
   - A done entry already returned true the same way before this diff.
   - Evidence: `internal/boardengine/board.go:559-576`; `internal/battencli/startguard.go`, `Unreleased` and `refuse`; `internal/battencli/owner.go:84`.

3. **LOW, `design`**, `internal/boardengine/doc.go`, about l.636: the doc says a dependent waits until the dossier is "closed done or removed", but closing it done does not release the dependent.
   - A dependency on a note is met only by a done operator step, so the dependent waits until a prune removes the dossier.
   - Evidence: `internal/boardengine/dependency.go:97-98`.

4. **LOW, `design`**, groundwork run of a `bug` entry: the red-first gate holds the writer's handoff although the profile tells it to commit nothing.
   - `ProseOnly` is false for an empty diff, so the entry is not exempt. The check then finds no added or changed test and answers pending.
   - The hold lifts only on a new commit or a decision recorded by the parent. The writer is told to add a test, which conflicts with the dossier passage.
   - Evidence: `internal/gateslot/redfirst.go:50-53`; `internal/loomshed/redfirstgate.go`, `exempt` (l.218) and `arrival`; `internal/loomcli/darnwiring.go`, `BugEntry`.

5. **LOW, `design`**, `internal/loomshed/dossierfile.go`, the `ErrDossierRefused` halt: its way forward can be wrong for the actual cause.
   - It says to restore the entry as an open task, which fits an absent or done entry. `MakeDossier` wraps every `validateWrite` failure in the same sentinel, and restoring the entry does not fix those.
   - The halt reason does include the underlying error.
   - Evidence: `internal/boardengine/dossier.go`, the `validateWrite` branch of `MakeDossier`.

**Tool calls (6 of 6)**
1. `store.go` end of `validateWrite`, `boardCriticalSection`, callers of `validateLabels`: my context lacked whether a later step catches a dossier turned into a task.
2. Grep for `KindNote` and `ClaimRunStart` callers, plus the first part of `startguard.go`: the start path was one hop outside the manifest.
3. Grep for empty-diff handling in the gate packages: my context lacked how the gates treat a run with no commits.
4. `labels.go`, `dossier.go` and `ClaimRunStart`: I had only a summary of them and needed the exact text for findings 1 and 2. This re-read files I had seen before the summary.
5. The rest of `startguard.go`, and the claim call sites in `owner.go` and `commitstatus.go`: needed to settle finding 2.
6. `multillm.go`, `viewcli/records.go`, `ProseOnly` and `redfirstgate.go`: needed for the output pointer, the new view record and finding 4. The done pointer is the chair's first output. The view record stayed open.

I made no throwaway repository and changed no file.
