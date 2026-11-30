```yaml
lens: fix-affected-set
outcome: reported
```

Task: checking that this round's fixes cover every member of each set-type finding (fix-affected-set).

**Unchecked list:** no set-premise finding left unchecked (F2, F4, F5, F6, F7, F11, F13 checked). F1, F3, F8, F9, F10 and F12 have no search of their own to rerun.

**Findings**

1. **LOW.** Changed text: `internal/boardengine/raddlefile.go`, `EndRaddleEntry` (F13).
   - **Summary:** a second direct status write in the same file, `ClearProjectRunStatus`, leaves an entry with no run status and still does not clear `ahead_of`.
   - **Evidence:** `raddlefile.go:458` sets `store.tasks[i].Status = nil` with no `clearEndedRunFacts` call. `internal/boardengine/doc.go` promises that "any write that leaves the entry with no run status clears it". A project carries no mark today, so only the doc's promise is broken, which is the same ground F13 was kept on.
   - **Other status writes:** none is another gap. `store.go:826` and `sketch.go:58` already clear the mark, and `draft.go:45` drafts only an entry with no status. `ownerset.go:292` writes a claim, a run status by its own comment.

2. **LOW.** Changed text: `internal/fabricengine/recordsreads.go`, `pairRecordsTip` (F7).
   - **Summary:** the doc comment on `ErrRecordsTipUnreadable` no longer lists every cause it marks.
   - **Evidence:** `recordsreads.go:24-26` says "The branch is absent where the read looks, or origin cannot be asked or fetched from." The error now also wraps a standing worktree whose task branch cannot be read, which is neither.

3. **LOW.** Changed text: `internal/agentconfig`, the new `ahead-check` role (F11).
   - **Summary:** the change description at `_lym/landing/summary.md` does not mention the new `agents.yaml` role, though this round edited that file for F2, F5, F6 and F12.
   - **Evidence:** its "Settings" section names only the `tapestry.yaml` `plan_ahead` keys, and nothing in it names `ahead-check: [scribe:prose]` or the seat's `ConfigRole`.

**Checked and covered**
- **F2:** only `jacquard-recipe.yaml` carries `approve_seam: plan`, and tapestry gets it by expansion. Sampler, darn, hardener, motif, arras, raddle and pawl have none, so the new `on_stuck` walk changes nothing for them. No other text outside `_lym` still describes the old `on_done`-only walk of `PastPlanApproval`.
- **F4:** rename, remove, prune and Sketch each have a row.
- **F5:** `countsAsPlanned` has one caller.
- **F6:** no spec or doc outside the edited files quotes the reason strings.
- **F11:** a search for sibling role names found no other role list to update.

**Tool calls**
- grep for direct status writes in `boardengine`: my context held only part of the package's write sites.
- grep for `approve_seam` and `on_stuck` across the recipes: I had seen only jacquard, tapestry and darn.
- grep for role names across docs, specs and patterns: the earlier search covered one sibling role.
- grep for `PastPlanApproval`, `on_done` path and reason text: needed to find stale twins after the edits.
- `sed` of `ownerset.go` and `boardengine/doc.go`: neither passage was in my context.
