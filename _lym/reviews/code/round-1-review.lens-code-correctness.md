```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I ran each function and branch the diff adds or changes against a concrete case.

**Per function: the case run, and the result**

- **`ParseForeignRef`**
  - `"ten:"` gives `("ten","",true)`, and `":x"` gives `("","x",true)`. Correct: `checkForeignWaits` refuses both.
  - `"a:b:c"` gives slug `b:c`, which `ValidateEntrySlug` refuses. Correct.
- **`checkForeignWaits`**
  - New `ten:x` with `listed` nil is refused; with `listed` erroring it is refused; a dependency the entry already holds is skipped. Correct.
  - A rename or merge of an entry that already holds `ten:x`: `held` is keyed by the old slug, so the dependency is judged as new. Wrong for a hub that has left the list (F3).
- **`ForeignRecord.Refreshed`**
  - Hub missing from `boards`, a read error, an entry done, open, or missing with a prior state of done or open: all correct.
  - A foreign plain project whose landing members are all done but whose status is unset reads `open` forever. Wrong (F2).
- **`ForeignRecord.Shown`**
  - Gone, unread, never read, and a handle known: all correct.
  - Gone combined with unread shows `(gone)`. Acceptable.
- **`ForeignRefs`**: skips done entries and deduplicates. Correct.
- **`RefreshForeignRecord`**
  - Empty refs: writes an empty record and `changed=false`. Correct.
  - Two dobbies reading at different instants: an older read can turn `gone` back to `open` for one tick. This is transient; done is sticky, so a met wait is never lost. Acceptable.
- **`showsAs`**: same length, same handle and state, unread mark flipped gives `false`. Correct.
- **`readForeignRecordLogged` and `DependenciesAt`**: an empty `boardDir` and an unreadable record both read as empty, logged once. Correct.
- **`Dependencies.metBelow`**
  - A foreign entry done is met; open, gone or absent is not.
  - A user note done is met; open is not; a feature note marked done is not. All correct.
- **`shown` and `shownPending`**: a local dependency gives its slug, a foreign one gives `Shown`. Correct.
- **`unmetDependencies`, `waitName`, `handlesOf` and `afterCell`**
  - A local entry with a handle shows the handle; without one it shows the slug; a pruned local slug is unmet as before; a foreign entry is unmet unless done. Correct, and behaviour matches the code it replaced.
- **`ComputeLayers`**: a foreign open or unread dependency gives depth 0 and layer A, a met one adds nothing, a chained waiter gets B, and a pruned local slug is still met. Correct.
- **`validateWrite`**: a foreign dependency skips the dangling and isolated checks and makes no cycle. Correct.
- **`Board.View`, `RenderToDisk`, `renderFiles`, `buildView` and `loadStore`**: each takes the record. Correct.
  - `checkRenders` and `renderOwnerWrite` call `Render` without the record, but use it only for file names, and `RenderToDisk` reads the record. Correct.
- **`ListTasksBrief`**: `After` comes from `shownPending`. Correct for `loadStore` reads.
- **`checkUserLabel` and `validateLabels`**: promoting a user note to a task is refused; a user note is accepted. Correct.
- **`withUserType`, `validateTypeLetters`, `isUserStep`**
  - With `user` already listed in `board.yaml`, the list is kept. A type `urgent` is refused. Correct.
- **`validateSlugIsFileName`**: a colon is refused on a new slug and on a rename; an existing slug stays patchable. No board on this machine holds a colon slug. Correct.
- **`DobbyForeignWaits`**: `Rerender` failing after the record was written leaves the board files stale. Wrong (F1).
- **`driverWaits`**: a prime dobby (`beamSlug ""`) matches `DrivingBeam ""`, and done waiters are skipped. Correct.
- **`readHubBoard`**: an unknown hub or a missing `board.json` gives an error, which marks the entry unread. Correct.
- **`owedForeignNotices`**
  - Never read (`""`), open, newly done, newly gone, and already told: all correct.
  - The sequence gone, then open, then gone again is told once; the reappearance is never told. Acceptable (LOW, F4).
- **`daemon.foreignWaits`**
  - A nil seam, a read error and a post failure (retried next tick) are correct.
  - If `UpdateState` fails after a line was posted, the line repeats every tick (F5).
- **`startReady`**: catch-up owed skips the reread; the refresh runs before `Deps.Tasks`, so a start can happen in the same tick. Correct.
- **`aheadDependencies` and `planAheadReader.planned`**: a foreign pending entry reads as a zero `Task`, so it is not planned and plan-ahead is not admitted. Correct.
- **`addedSiblings`**: two tasks sharing the same foreign dependency are siblings, and a foreign dependency is never "met" without the record. Correct.

**Findings**

- **F1. MEDIUM, design.**
  - Location: `internal/battencli/foreignwaits.go:137-148` (`DobbyForeignWaits`).
  - Summary: if `Board.Rerender` fails after `RefreshForeignRecord` has already written the changed record, no later tick redraws the board files. The next refresh compares against the written record, so `changed` stays false. The README's After cells and layers stay stale until some unrelated board write renders. The failed tick also returns an error, which skips that tick's landing and gone lines.
  - Evidence: `foreign.go` `RefreshForeignRecord` sets `changed = !written.showsAs(current)` inside `UpdateJSON`, then writes. `foreignwaits.go:141-147` only rerenders when `changed` is true.
  - Fix: decide whether to rerender from something that survives a failure. Either compare the record against what the board files last rendered, or write the record only after the rerender succeeds. Do not report the render failure as a read failure.
- **F2. MEDIUM, design.**
  - Location: `internal/boardengine/foreign.go` `Refreshed`, the `index >= 0 && isDone(board.Entries[index])` branch.
  - Summary: a foreign entry is judged done by its status alone. A plain project on the other hub whose landing members are all done, but whose status was never set, keeps the wait open forever. This board's own `Dependencies.metBelow` counts that project as met.
  - Evidence: `store.go:528` `isDone` checks status only. `dependency.go` `metBelow` treats a plain project with all landing members done as met.
  - Fix: judge the foreign entry with `NewDependencies(board.Entries).met(slug)`, keeping the note rule of the decision (a note is met when done).
- **F3. LOW, design.**
  - Location: `internal/boardengine/foreign.go` `checkForeignWaits`, where `held` is keyed by `entry.Slug`.
  - Summary: a rename (or a merge into a new slug) of an entry that already holds `ten:x` judges `ten:x` as a new dependency. Once hub `ten` leaves `lym creel hubs`, the rename is refused. This contradicts the change description's claim that only newly added references are judged.
  - Evidence: the `renamedTo` and `renamedFrom` handling at `board.go:209-212` is not passed to `checkForeignWaits` (`board.go:261`).
  - Fix: map `renamedFrom` to `renamedTo` when building `held`, as `checkNewSlugs` takes `renamedTo`.
- **F4. LOW, design.**
  - Location: `internal/dobbyengine/foreignwaits.go` `owedForeignNotices` and the memory write in `foreignWaits`.
  - Summary: when a wait told `gone` reads `open` again, `told` keeps `gone`. A later second removal then owes no line, so the orch never learns the entry was removed again.
  - Evidence: `owedForeignNotices` emits nothing for `ForeignOpen`, and `told[notice.ref]` is updated only for emitted notices.
  - Fix: clear the told entry when the wait reads open.
- **F5. LOW, design.**
  - Location: `internal/dobbyengine/foreignwaits.go` `foreignWaits`, the final `UpdateState` and the `ReadState` warnings.
  - Summary: a failed memory write after a successful post loses the told state, so the same line goes to the orch again every tick until the write succeeds. Both failure warnings use plain `logger.Warn`, which logs once per tick rather than once per episode.
  - Evidence: the `UpdateState` call follows the `Notice` loop. The `logger.Warn` calls on the `ReadState` and `UpdateState` errors are not episode-guarded.
  - Fix: record each told state before or with the post, or guard the repeat, and log both failures through a `logger.Episode`.

**Tool calls**

1. Read `isDone`, `Render` callers, the prime dobby's `Geometry.Slug`, `DrivingBeam`, and a scan of local `board.yaml` and `board.json` files for a `user` label. The manifest lacked the done rule, the non-disk `Render` callers, the prime slug convention and existing `user` labels.
2. Read `board.go:296-345` (the in-write render and `checkRenders`) and `ownerset.go` `renderOwnerWrite`, plus the `renamedTo` lines. These are the `Render` call sites and the rename path that `checkForeignWaits` sits beside.

I created no throwaway repositories.
