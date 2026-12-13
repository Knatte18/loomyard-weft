```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I found what reads or describes it, whether the diff updated it, and what it leaves wrong.

**Per change, the affected set and whether it is covered**

1. **Signature of `ComputeLayers` and `RenderOrder`, which now take a `ForeignRecord`.** Callers are `store.go`, `render.go`, `view.go`, `export_test.go`, `layer_test.go` and `layer.go`; nothing outside `boardengine` calls them. Covered.
2. **`Dependencies` judges foreign refs and the `user` note through `WithForeign`, `DependenciesAt` and `Board.Dependencies`.**
   - Code callers are covered: `dobbyreads.go` at :143, :365 and :713, `accountpick.go:156`, `aheadwiring.go` at :177 and :276, and `store.go:849` with `render.go:429`.
   - These code callers still build the index without the record: `store.go:257` for the cycle check and `siblings.go:338` for sibling notices. A foreign ref read there as never met is harmless for both.
   - Docs:
     - `dependency.go`'s type doc is covered.
     - `dobbyreads.go:695`'s `DobbyTasks` doc is covered.
     - `boardengine/doc.go:23` is not covered.
     - `boardengine/doc.go:371-372` is not covered.
     - `dobbyengine/starts.go:38`, the `PendingDependencies` field doc, is not covered.
3. **`BriefTask` gains an `after` JSON key, and the `list --text` after cell now prints `After`.** `text.go` `afterText` and its doc are covered, as is `foreign_test.go` `assertWaiter`. `boardcli/doc.go:73`, which describes the `--text` after cell, is not covered.
4. **After cells and viewer waits name a foreign entry `ten:T3`, through the new `aftercell.go` and `view.go` `viewEntry`.** `render.go` was moved, so it is covered. `boardengine/doc.go:806` (new) is covered. `boardengine/doc.go:372` is not covered (see 2).
5. **Built-in `user` type with handle letter U.**
   - `config.go` `LoadConfig`, the `config_test` rows and helpers, `boardcli/verbs_test.go` `userPair`, and `boardengine/doc.go:75-77` are covered.
   - The README section order is not covered: `render.go` `leadingNoteTypes` now puts Operator steps first, but `docs/overview.md:536` still says Sketches first.
6. **`validateSlugIsFileName` now refuses a colon, with a new message.** No test asserts the old text. Callers are `rename.go:83`, `task.go:652` and `ValidateEntrySlug`. No local hub's `board.json` holds a slug with a colon. Covered.
7. **Config: new `ForeignHub` field.** Only `boardcli/cli.go:199` wires it. `OpenHub`/`HubConfig` and the other `boardengine.Config{...}` constructions (`pusher.go:211`, `wire.go:1522`, `machinecli`, `--board-path`) refuse a new foreign dependency, as the doc says. The write-path behaviour itself is another lens's call.
8. **New files `foreign-waits.json`, `lymdirs.ForeignWaitsFileName` and `fabriclayout.ForeignWaitsFile`.** The name lives only in `lymdirs`, and `PATTERN-lym-files.md` lists the file among the `.lym` caches. Covered. The lock sits at `path + ".lock"`, which matches existing `.lym` cache records such as `dobbyengine/state.go:284` and `fabricengine/failedpush.go:59`.
9. **Dobby `State.ForeignWaits` and `Deps.ForeignWaits`.** `dobbyengine/doc.go:494` (new), `loop.go` and the wiring in `beamcli/dobbydeps.go` are covered.
10. **Help strings for upsert and set-deps.** Covered. The trimmed lines keep their meaning.
11. **Stencils, `orch-role.md` and `board-policy.md`.** New text was added and no prior rule was dropped. `role-triage.md:47` and `beam-template-triage-agent.md:43` ("set no depends_on") are unaffected.
12. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.
13. **Commit messages and departures.** No commit carries a `Pattern-Departure:` trailer. The other-machine departure is stated only in the change description, so the scope lens and the handler own it.

**Findings**

- **LOW, consistency** — `internal/boardcli/doc.go:73`: the package doc still says `list --text` ends a waiting entry's row "with `after` and those slugs". The cell now names another hub's entry by shortname and handle, such as `ten:T3`, which is never a slug (evidence: `text.go` `afterText` in diff 005, and `boardcli/doc.go:73`).
- **LOW, consistency** — `internal/boardengine/doc.go:371-372`: the package doc says a dependency "the board no longer holds is met" and that the After cell "still lists such a dependency by its slug". A `<hub>:<slug>` dependency is held by no entry of the board, yet it stays pending until the record holds it done (`dependency.go` `metBelow`). It is also named by its handle, not its slug (`aftercell.go` `waitName`).
- **LOW, consistency** — `internal/boardengine/doc.go:23`: the doc still says a dependency on a note is met only once it is promoted and lands, or removed, "whatever its status". The diff makes an exception for a closed `user` note (`dependency.go` `metBelow`: `isUserStep(entry) && isDone(entry)`). It states that exception only at doc.go:77, so line 23 now contradicts it unqualified.
- **LOW, consistency** — `docs/overview.md:536`: the overview still says the README renders "one section per note type label, Sketches first". `render.go` `leadingNoteTypes` is now `{UserType, SketchType, researchType}`, so the Operator steps section comes first.
- **NIT, consistency** — `internal/dobbyengine/starts.go:38`: the `TaskView.PendingDependencies` field doc says "the slugs of the entries the task depends on that are not done". It now also holds `<hub shortname>:<slug>` values, judged by the foreign record (`battencli/dobbyreads.go:730`).

**Tool calls**

1. A grep for callers outside `boardengine` of `ComputeLayers`/`RenderOrder`, assertions of the old slug message, docs that mention handle letters and `pending`, stencils naming `depends_on`, and dobby doc keys. My context held only the definitions, not the docs and stencils.
2. A grep of `boardengine/doc.go`, `docs/overview.md`, `boardcli/doc.go`, `cli.go` and the role and policy files for lines describing the changed behaviour. My context lacked those doc texts.
3. A grep for the precedent of `path + ".lock"` and for the tracked-lock test, plus `boardengine/doc.go:365-375`. This was to judge the new record's lock path against PATTERN-lym-files and to read the start-order doc line.

I created no throwaway repositories.
