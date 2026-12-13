```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces the diff's changes to the Goal points of the decision record, which has no Rulings and no Added-after-Discussion entries.

**Per decision (Goal point): the changes that build it**

- **D1.** `depends_on` takes `<hub shortname>:<slug>` and stores the slug.
  - Built by `foreign.go` `ParseForeignRef` and `ForeignRefSeparator`, and by the `store.go` `validateWrite` skip for foreign values.
  - The new rule in `task.go` `validateSlugIsFileName` refuses a colon in a slug.
  - The `boardcli/cli.go` help for upsert and set-deps describes the form.
- **D2.** After and `list --text` show the entry as `ten:T3`, never by slug.
  - Built by `aftercell.go` `waitName`/`handlesOf`, `ForeignRecord.Shown`, `Dependencies.shown`/`shownPending`, `BriefTask.After`, `text.go` `afterText` and `view.go` `WaitsOn`.
  - Partly built: before a first read the name is the slug (see F2).
- **D3.** The dobby reads the other hub's board, writes nothing there and sends no mail. Built by `battencli/foreignwaits.go` `DobbyForeignWaits`/`readHubBoard`, and by the wiring in `beamcli/dobbydeps.go` `ForeignWaits`.
- **D3a.** Only a hub `lym creel hubs` lists may be named; any other prefix is refused at write. Built by `foreign.go` `checkForeignWaits`, `boardcli/foreignhub.go` `listedHub`, `Config.ForeignHub` and the `cli.go` wiring.
- **D3b.** Where the other hub's board is read from:
  - A hub on this machine is read from its Bolt checkout through the registry. Built by `readHubBoard` via `creelcli.HubPathOf`.
  - A hub on another machine is read from its Bolt origin, fetched on the queue pass. No change builds this (F1).
- **D3c.** The dobby records state and handle; done ends the wait; gone keeps it and tells the orch; unread keeps it, marked unread with the last handle.
  - Built by `ForeignRecord.Refreshed`/`Shown`, `RefreshForeignRecord`, `Dependencies.metBelow` (the foreign branch), and `dobbyengine/foreignwaits.go` `owedForeignNotices`.
  - The record's path is new: `lymdirs.ForeignWaitsFileName` and `fabriclayout.ForeignWaitsFile`.
- **D4.** The dobby treats an open foreign dependency like a local one for a start, and posts a line when it lands.
  - Built by `DependenciesAt` in `dobbyreads.go` (`HubSlots`, `dobbyRunViews`, `DobbyTasks`), `Board.Dependencies` in `accountpick.go` and `aheadwiring.go`, and `ComputeLayers`/`RenderOrder` taking the record.
  - The line is built by `daemon.foreignWaits` in `startReady` and `State.ForeignWaits`.
- **D5.** A wait on something that is no entry names the entry that makes it. Built by the new line in `heddleengine/board-policy.md`.
- **D6.** Dropped: the other hub notifying the waiting hubs. Correctly nothing.
- **D7.** Built-in note type `user`, handle letter U. Built by `userstep.go` `UserType`/`withUserType` and `config.go` `LoadConfig`; `validateTypeLetters` now refuses a configured type on U.
- **D8.** A `user` note never runs and is never promoted; an entry waits on it through `depends_on`, shown as `U2`. Built by `userstep.go` `checkUserLabel` (wired in `labels.go` `validateLabels`) and by local handles in `aftercell.go`.
- **D9.** Closing it done ends the wait. Built by the `dependency.go` `metBelow` clause `isUserStep(entry) && isDone(entry)`.
- **D10.** `lym board list --text --label user` is the operator's list. The existing label filter (`hasAllLabels`) serves it, and `board-policy.md` names it.
- **D11.** The orch files a `user` note in place of keeping the step in the orch note or the chat. Built by `contracts/orchrole/orch-role.md`.
- **D12.** The orch role and the board policy say so. Built by `orch-role.md` and `board-policy.md`; both cover D1 and D7.

**Per change: what it traces to**

- These trace to their Goal points as listed above:
  - the foreign reference parse and check, the record and refresh (D1, D3, D3a, D3c);
  - the dobby's foreign waits and notices (D4);
  - the After and listing names (D2);
  - the user type (D7–D10);
  - the stencils (D5, D11, D12).
- The README section "Operator steps", leading the note sections (`render.go` `leadingNoteTypes`/`typeHeadings`), traces to D7 and D10: it is how the new type renders.
- These changes are forced by a traced change:
  - The `findCycle` move to `dependency.go`, the After-cell move to `aftercell.go`, and the lowered ratchet entries in `cmd/lym/filelength_test.go`. They keep files under the ratchet, and `store.go`/`render.go` now count 1273/1079.
  - `beamcli/dobbydeps.go`: the `Notice` line collapsed so the new `ForeignWaits` line fits the cap; the file is now at 1303.
  - `dobbyengine/loop.go`: the `TickStarts`/`NearestOrch` comments were trimmed. The file stood at 1000 lines at the base and stands at 1000 now, so the new `ForeignWaits` field forced it.
  - `boardcli/cli.go`: the removed set-deps comment line and the trimmed upsert help lines. The file stood at 1529 at the base and stands at 1529 now; the commit says "upsert help under its cap".
  - `pattern/PATTERN-lym-files.md`, `lymdirs`, `fabriclayout`: the new cache file.
  - Test updates: `config_test`, `layer_test`, `verbs_test`, `export_test`, `dependency_test`.
- No change is unrequested scope.

**Findings**

- **F1.** MEDIUM, class `decision`. Location: `internal/battencli/foreignwaits.go:176`, `readHubBoard`, and `internal/boardcli/foreignhub.go:13`.
  - The Goal's clause "a hub on another machine from its Bolt repository's origin, fetched on the dobby's queue pass" is built by no change. `readHubBoard` reads only through this machine's hub registry.
  - The departure is recorded only as the writer's claim in `_lym/landing/summary.md` (Design decisions, "Only hubs on this machine are read", follow-up note `foreign-wait-origin-read`). There is no `Pattern-Departure:` trailer and no Ruling.
  - Its reasoning holds as far as the code goes: `internal/creelcli/hubsverb.go:52` says "list the other hubs of this machine", built on `records.Live()`. So under the Goal's own write rule the clause cannot arise, and the two clauses conflict.
  - Fix: leave the code in place and defer to the run's parent. The parent either rules the clause unreachable under the hub-list clause, or files the origin read as a new task.
- **F2.** LOW, class `scope`. Location: `internal/boardengine/foreign.go:61`, `ForeignRecord.Shown`.
  - The Goal says After and `list --text` show the entry "by the other hub's current handle, such as `ten:T3`, never by its slug".
  - Until a dobby's first read, `Shown` returns the slug, as `ten:standing-approval (unread)`. This is pinned by `foreign_test.go`, `HubNeverReadShowsTheSlug` and the `assertWaiter` call after `SetDeps`.
  - With no dobby running, the slug stays shown indefinitely. The summary records it as a design decision, with no ruling.
  - Fix: read the named hub's board at the write that adds the dependency, through the same hub lookup `listedHub` makes, and seed the record with the handle. Or defer the choice to the parent.

Tool calls:
1. `wc -l` of `loop.go`, `cli.go`, `dobbydeps.go`, `render.go` and `store.go`, and the base line counts of `loop.go` and `cli.go`. My context lacked whether the trimmed comments and help lines were forced by a line cap.

No throwaway repositories were created.
