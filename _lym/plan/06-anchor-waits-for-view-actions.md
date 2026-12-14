# Card 6 — an anchor move waits while an owner it ends holds a live view action

**Edit:**
- `internal/fabriccli#anchorDeps`
- `internal/fabriccli#moveAnchor`
- `internal/fabriccli#hubAnchorDeps`
- `internal/fabriccli#anchorCommand`
- `internal/fabriccli#anchorFake`
- `internal/fabriccli#anchorFake.deps`
- `internal/fabriccli#TestChangeAnchor`
- `internal/fabriccli_test#TestCommand_Anchor`

**Extends:**
- `internal/fabriccli/doc.go`

**Uses:**
- `plan:internal/runproc#RoleViewAction`

**After:**
- `1-runproc-view-action-role`

**Intent:**
`lym fabric anchor`'s move ends every process of each owner whose dobby it ends, but those of the push, sync and orch roles (`moveAnchor`'s `EndDobbies` call).
For the prime those owners are `HubOwner` and each local beam's slug; for a beam, the beam's slug (`dobbyWorktrees`, `hubAnchorDeps`'s `dobbyOwner`).
That would end a hub view action's child registered under any of them (D9), so the move waits for those children as it waits for a dobby pass in flight.

- `anchorDeps` gains the field `ViewActions func(worktrees []string) ([]string, error)`: for each worktree named, the live `runproc.RoleViewAction` records of the owner its dobby registers under, each described as `<verb> of <owner> (pid <pid>)`, the verb being the record's `Argv` after the binary.
- `moveAnchor` runs a second wait right after the passes-in-flight wait and before the parent lock: while `ViewActions(dobbies)` names any child, it notes `waiting for the hub view actions <list>; end each with the end action on its item in the hub view (lym view open) of its owner's hub, or, when no hub view server runs it any more, end its process group with kill -TERM -<pid>`, then sleeps `anchorPassPoll`.
  The second way forward covers a child whose server ended before it did, which no item offers to end.
  A failed read or a cancelled sleep ends the verb through `fail`, as the passes wait does.
  The wait is reached by a move of the prime or of a beam whose owners hold a live `view-action` record once every refusal before it passed; a move of a plain pair ends no dobby and lists no worktree, so it never waits.
- `hubAnchorDeps` fills `ViewActions` with `runproc.List(runProcDir, dobbyOwner(worktree))` filtered to `runproc.RoleViewAction`.
- An action the view starts between the wait and the end is ended with the owners' processes; D9 accepts that window, and the move ends nothing it did not end before.
  `anchorCommand`'s help gains one sentence saying the move also waits for the hub view's actions of the owners it ends.
  `internal/fabriccli/doc.go` gains one sentence after "A move ends the dobbies it must": the move first waits while an owner it ends holds a live `view-action` record.

Tests:
- `TestChangeAnchor` (tier0): `anchorFake` gains a `viewPolls` count and its `deps()` a `ViewActions` that names `"config of " + worktree` for the acting worktree while `polls` is below `passPolls + viewPolls`.
  The subtest "A move of a beam runs its steps in order and starts the dobby again" sets `viewPolls = 1` and wants its call list to hold, after the two pass waits, `note waiting for the hub view actions config of beam1 …` and `wait`, before `parent-lock`.
  It adds well under 0.1 seconds to one tier0 run.
- `TestCommand_Anchor` (tier1) gains a subtest on a hub of its own with a local beam: the test starts `sleep 60` in its own group and registers it with `runproc.ChildRecord(pid, runproc.RoleViewAction, argv)` under `runproc.HubOwner`, runs `anchor <prime> --set sub` in a goroutine, sees it unfinished after three poll intervals, ends the sleep, and sees the move finish.
  It then does the same with the sleep registered under the beam's slug and the move back to `.`.
  The note's wording is the tier0 subtest's.

**ImpactSummary:** One new seam and one wait step in the anchor move, filled by one runproc read; one tier0 subtest and one tier1 subtest change; no refusal changes.

**Commit:** 6: fabric anchor: wait for the hub view's actions of the owners a move ends
