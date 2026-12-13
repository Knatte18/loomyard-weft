```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every branch and string the diff adds or changes, each with a concrete input.

**Per function or branch: the case run, and the verdict**

- **`judgeTriageCreate`, new `case field == "title" && len(removed) > 0` (`internal/boardengine/triageguard.go:227`).**
  - **Merge folding one note in.** `merge(["plain"], darn("kept", {title:"Kept and plain"}))`: `judgeTriageChange` gives `created=[kept]`. `judgeTriageRemove(plain)` passes (listed, a note, no outsider text, `createdSlug="kept"`), so `removed=[plain]`. `changedFields(kept note, kept task)` holds `title`, `kind`, `recipe`, `profile` and `status`, and the title case matches. **Pass, correct.**
  - **Group of one (boundary `removed=nil`).** `upsert(darn("kept", {title:"Retitled"}))`: `len(removed)==0`, so it falls to the default and refuses with "cannot change the title of \"kept\" in a create write; way forward: …". **Correct.**
  - **Merge whose `remove_slugs` names only the kept slug.** `kept` is still in `afterSlugs`, so nothing is removed and the title change is refused. **Correct.**
  - **Merge whose `remove_slugs` names a slug the board lacks.** Nothing leaves `loaded`, so `removed` stays empty and the title is refused. **Correct.** It behaves as a group of one.
  - **Merge folding in a note that carries `outsider_text`.** `judgeTriageRemove` refuses before `judgeTriageCreate` runs, so the title case is never reached. **Correct.**
  - **Can `removed` be non-empty without folding into the created task?** No. `judgeTriageRemove` refuses any removal unless exactly one task is created in the same write (`triageguard.go:123-129`, `:185`). `judgeTriageCreate` runs only for the one note-to-task entry (`:156-162`). So `len(removed) > 0` holds exactly when the write folds other notes into the created task, on every write path that reaches `checkTriageStrand` (`board.go:238`).
  - **Motif merge with a title.** It passes: the guard already allowed a motif recipe with removed notes, and the title rule follows "folds in other notes". This is consistent with the comment at `:195`. **Correct.**
  - **Emptied title `""` in a merge.** It passes. The board checks no title value for any writer: `validateUpsertFields` checks keys only (`store.go:453`), and the guard bounds which fields change, not their values, as it does for `body`. This is not a defect of this change.
  - **Field name.** `replayFields` names the field `"title"` (`internal/boardengine/replay.go:202`), so the string case matches what `changedFields` reports. **Correct.**
- **`triageWrites` constant (`triageguard.go:71-75`).** The concatenated string reads as one well-formed way-forward clause, and each refusal that appends it still ends in it. The test fragments it changes ("lym board merge") still match. **Correct.**
- **`triageAgentWrites[0].how` (`internal/dobbyengine/triageagent.go:72-78`).** This is string concatenation only. The sentence boundaries are intact ("… keeps its title. " then "A bundle takes …"), and `startTriageAgent` still emits it as one list item. **Correct.**
- **Doc comments in `boardengine/doc.go:435` and `dobbyengine/doc.go:919` and `:935-936`.** These change no behaviour, so there is nothing to run.

**Findings**

None. Every changed branch and error path gives the right result on the inputs above, and no state is left inconsistent: a refusal fires inside the write section before the save, which the test's byte-identical check confirms.

**Tool calls**

1. Read `internal/boardengine/replay.go:195-215` and `validateUpsertFields` in `store.go`, with a grep of `task.go`. My context lacked the field name `changedFields` reports for the title and whether the board refuses an empty title.

**Throwaway repositories:** none created.
