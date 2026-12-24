```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `c5ad797dd..HEAD`. I traced every case by reading and ran no tests.

## List: function or branch, case, verdict

**`actionguard.go`**
- `settleActions`, removal loop:
  - A run agent removes a draft: refused, correct.
  - A done action is pruned: passes, correct.
  - **A run agent renames an action: passes, wrong (F1).**
- `prior` and `keptDependencies`:
  - Nil or empty depends_on, a removed slug, a foreign ref, and an entry merged away and upserted again: correct.
  - A raddle filing (`ownRewrite`): correct for the stamp.
- `judge`, writer check:
  - Create, body change and script change by a run agent: correct.
  - **Released action given status `""` by a run agent: passes, wrong (F2).**
- `checkActionStatus`:
  - nil to `""`, draft to `""`, failed to `""`, running to nil, done to nil, new with nil, `""` or `done`, and `abandoned`: correct.
- `readScripts` and `checkScript`:
  - Nil reader, empty config, config load error and unknown name: correct. The error is wrapped and names the entry.
- `checkRelease`:
  - Orch with `operator_release`, orch without it, and a script gone from the config: correct. The last leaves no stamp.
- `checkAddedWaits` and `outermostOpenBeam`:
  - Foreign dep, nested beams, a dep that is itself the outermost beam, a project loop and a missing project: correct.
- `stamp`:
  - New action, operator release, orch release, operator script change, orch script or waits change, and operator waits change: correct.
- `refuseActionStatusPush`: missing entry falls through to `ErrTaskNotFound`; an action is refused. Correct.
- `checkActionLocks`:
  - Direct prune, removal and rename: correct.
  - **Strip or rename arriving through a replay: wrong (F3).**
  - **Raddle filing that moves a running action's wait: wrong (F4).**

**`actionentry.go`**
- `ActionStatusText` (nil, `""`, a word), `checkActionFields` (blank script, normal priority, script on a note), `checkActionKind`, `refusePromotion`: correct.
- `frontWaits` (no open action, draft, done and abandoned front, front in a beam): correct.

**Rest of `boardengine`**
- `checkCycle`: action to front to action, membership-only cycle, and a cycle without fronts: correct.
- `FileFrontTask` re-check: refused before the save, correct.
- `releases`, `stampReleases`, `applyDraftRule`: action with nil, `""`, draft and failed: correct.
- `checkParkedReleases`, `checkMovable`, `checkArrasReleases`: correct.
- `handleLetter`, `validateTypeLetters`, `kindRank`, `kindName`: correct.
- `ComputeLayers`: draft, running, failed and released action with an open dep: correct.
- `MergeTasks`:
  - Project not carried onto an action: correct.
  - **Issues carried onto an action: misleading error (F5).**
- `waitedOnBy`, `actionsSection` (no rows), `viewEntry`, `sectionOf`, `openMembers`, `ListMembersBrief`: correct.
- `board.html`: `actionsView` with no match, and an absent `script` in the search: correct.

**Config**
- `LoadConfig` and `script`: no file, null map, null entry, blank command, timeout 0 and unknown key: correct.
- `addShapedEntries`:
  - Nil shape, nil `Entries` and a map the template already fills: correct.
  - `timeout_min=5` through the null tag resolves to an int: correct.
- `refuseAgentActionWrite`: `--set`, `--unset`, editor and menu, in every layer: correct.

**`hubview`**
- `currentEntry`, `removeAction`, `setEntryStatus`, `actionRowActions` (done, running, parked draft, released, failed): correct.
- `section` with no actions, `anyRow`, `detail`, `boardFormOf`: correct.

## Findings

**F1. MEDIUM, design. `internal/boardengine/actionguard.go:89` (`judge`)**
- **Summary:** A run's agent can rename an action, though D1 lets only the operator and an orch change one.
- **Evidence:**
  - `board.go` applies `renameSlug(loaded, …)` before it calls `settleActions`, so `prior` finds the entry under its new slug.
  - `changedFields` compares only `replayFields.Fields`. The slug is that table's `Key` (`replay.go:199-202`), not a field, so nothing counts as changed.
  - The removal loop finds the renamed slug still present, and `Store.Rename` checks no writer.
- **Case:** strand `ly:some-task:weaver` runs `Rename("a","b")` on a draft action, and the rename is saved.

**F2. MEDIUM, design. `internal/boardengine/actionguard.go:89` (`judge`)**
- **Summary:** A run's agent can make a released action a draft again by writing status `""`.
- **Evidence:**
  - `replayFields` compares status through `statusText` (`replay.go:213`), so nil and `""` read as equal and the writer check sees no change.
  - `checkActionStatus` reads `""` as a wanted draft and passes it, since the held status is empty.
  - `applyDraftRule` (`draft.go:38-50`) then stores `draft`.
- **Case:** strand `ly:some-task:weaver` runs `set-status {"slug":"a","status":""}` on a released action, which ends as `draft`.
- **Why nothing else stops it:** `checkRelayWrite` and `checkModuleWrite` compare whole entries and run after the draft rule. The triage guard also runs after it. No such guard covers an ordinary run agent.

**F3. MEDIUM, design. `internal/boardengine/actionguard.go:250-262` (`checkActionLocks`), reached from `replay.go` `changeEntry`**
- **Summary:** In a replay, the lock on a running or done action refuses the board's own strip or rename of a wait. The goal says such rewrites are let through.
- **Evidence:**
  - `changeEntry` applies the action's new depends_on while the removed entry is still on origin's board, because removals run later as `departures`.
  - `keptDependencies` therefore strips nothing, the lists differ, and the change is refused.
  - `removeEntry` then refuses the removal as `dangling dependency`, since the action still names the slug.
- **Case, rename:** a local rename of `t` to `u`, where done action `a` waits on `t`, is replayed onto a moved origin. `u` is added, `a` keeps `t`, and `t` stays, so origin holds the entry twice.
- **Case, removal:** a local removal of `t` is dropped and reported refused.
- **Scope:** run-held tasks already have this limit through `scopeChanged`. For done entries it is new. `doc.go` says the board's own strips and renames pass both locks, and that the locks hold in the replay too.

**F4. LOW, design. `internal/boardengine/actionguard.go:250` (`checkActionLocks`)**
- **Summary:** A raddle filing that moves a running action's wait off the run's entry is refused as a whole, though it is the board's own rewrite.
- **Evidence:**
  - `settleActions` gets `ownRewrite`, but `checkRunLocks` calls `checkActionLocks(loaded, after)` without it.
  - `repointDependents` (`raddlefile.go`) skips only done entries and run-held ones, and `RunHolds` is false for the plain status `running`.
  - The refusal is not wrapped in `ErrRaddleRepointRefused`, so the caller cannot recognise it.
- **Reach:** narrow. The running action must still wait on an open run entry, such as one reopened after the start.

**F5. LOW, design. `internal/boardengine/store.go:1066` (`MergeTasks`)**
- **Summary:** Merging a note that records issues into an action fails with an instruction the caller cannot follow.
- **Evidence:** the merge sets `upsert["issues"]` from the removed entries. `UpsertTask` then runs `checkActionFields`, which answers `action "a" has issues … drop the issues field`, though the payload carried none.
- **Note:** the refusal itself is right and nothing is saved. Only the way forward is wrong.

## Tool calls
1. `scalarSetTag`, `recordupsert.go`, and hubview `Render` and `section`: my context had only the callers of the first, and the diff showed only fragments of the last two. I needed the null-tag result, whether `--record-file` can mark an action, and the no-actions case.
2. hubview `boardFormOf`, the places that set `StrandName`, and the `replayFields` names: I needed the form loop, who writes with no strand name, and proof that slug is no compared field.

I created no throwaway repository.
