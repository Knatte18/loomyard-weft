```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points (code-scope lens).

The answer key is a decision record alone, with no `Added after Discussion` entries.

**Changes, each with the goal point it traces to**
1. `actionconfig` (config, doc, template, test): the `holds_landings` key. Traces to D2.
2. `boardengine` `Task.Holds`, the payload key, the refusal on other kinds, `BriefTask.Holds`, and the `boardcli` help. Traces to D7 with D1's refusal, and to the export of `holds`.
3. `actionhold.go` `HoldingActions`, `checkHoldsExist`, `checkAddedHolds`. Traces to D7 and the exported reading. One clause traces to nothing the entry asks for, see S1.
4. `dependency.go` cycle edges and messages. Traces to D3, including a front task that waits through a held task.
5. `actionguard.go` stamp, prior and `replayedOwnWaits`. Traces to D6.
6. `checkActionLocks`, `scopeChanged`. Traces to D9, the refusal on running and done actions.
7. `references.go`, `prune.go`, `rename.go`, `removeEntry`, `taskguard.go`, `replay.go`. Traces to D7, "treat `holds` as `depends_on`". The shared strip helper is forced by it, and by the `store.go` length ratchet.
8. `actionview.go`, `view.go`. Traces to D9, held tasks marked on the row.
9. `actionengine/report.go` through `WaitedOnBy`. Traces to D8's failed line.
10. `landingshed` `HoldDeps`, `finalize_hold.go`, the calls in `finalize.go`, batch and gather. Traces to D7.
11. `landedOnParent` moved to `finalize_queue.go`, `nothingLeftToLand`. Forced by 10 and by "finalize.go may only shrink" (1406 to 1400).
12. `loomcli` `landinghold.go`, `landingdeps.go`, `landinggather.go`. Traces to D7. The compaction in `landingdeps.go` is forced by its length ratchet.
13. `parentlock` `Wait.Hold`, `reviewstatus.go`. Traces to D7, a wait with a cause.
14. `battencli` place count and hub slots. Traces to D7, takes no run place.
15. `battencli` `DeclaredWait`. Traces to D7. Its source differs from the entry's text, see S2.
16. `docs/overview.md`, `docs/hub-view.md`, `landingshed/template.yaml`. Traces to D11 and the docs of the whole feature with the worked example.
17. `board-entry-types-spec.md` and package docs. Forced by 1 to 15.
18. `PATTERN.md`, `pattern/PATTERN-landing.md`. The declared PATTERN change, landed with the declared text.
19. `cmd/lym` ratchets and the wait list, seam tags, `envkit`, `intentionallyNil`. Forced by 7, 10 and 12.
20. Removal of the line "Its caller tells it every path it touches." from `dobbyengine/doc.go`. Forced by the file length cap once 14 and 15 added doc lines, as commit 253808c1d says.
21. Tests, including the tables in `finalize_recheck_test.go`. Forced by the traced changes and the test-count rule.

**Goal points, each with the changes that build it**
- D7: 2, 3, 7, 10 to 15.
- D2 key: 1.
- D3: 4.
- D6: 5.
- D9: 6, 8.
- D11: 16.
- D8 failed line: 9.
- Docs of the whole feature: 16.
- Exports: 2, 3, 12, 14, with S2's difference.
- `finalize.go` only shrinks: 11.
- None is without a change. `internal/hubview` and `internal/testkit/mergekit` have no change though the entry estimates some. The hub view gets the mark through `ViewEntry.WaitedOnBy`, and I found no work left undone there.

**Findings**

S1. LOW, scope, `internal/boardengine/actionhold.go#checkAddedHolds`
- Summary: a change of an action's `script` that adds no hold is refused when the new script lacks `holds_landings`, which the entry does not ask for.
- Evidence: in diff 009, the early return in `checkAddedHolds` passes only when `before.Script == now.Script || len(now.Holds) == 0`. A test row pins the refusal: "a holding action takes no script without holds_landings" in `action_test.go`.
- D2 and D7 refuse only "a write that adds" to `holds`, and D7 says "Slugs already on the list are not checked again."
- In its favour, it closes a way around the key: hold under one script, then switch to another. The change description states it openly. The fix is to drop the clause and its row, or have the parent rule to keep it.

S2. NIT, scope, `internal/battencli/dobbynotice.go:247`
- Summary: the declared wait reads the run's wait record, not the board's reading of the actions that hold a task, which the entry's Exports line says it calls.
- Evidence: `dobbynotice.go:247-250` calls `parentlock.ReadWait` and tests `wait.Hold`. The entry says the reading is "called by the Finalize seam in internal/loomcli and by the place count and the declared wait in internal/battencli".
- The asked behaviour, that the hold joins `DeclaredWait`, is built. The record also covers a wait on an unreadable board, which `HoldingActions` could not show. I would accept it as it stands.

**Tool calls**
- One: `docs/overview.md` lines 584-650 and its `lym action` mentions. The parent's earlier prints of that span were cut off, and I needed it to judge "the docs of the whole feature".

No throwaway repository was created.
