```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the goal points of the board entry (code-scope lens). The answer key is a decision record alone, and it holds no `Added after Discussion` entries.

**Changes, and the goal point each traces to**

| Change | Traces to |
|---|---|
| `actionentry.go`, `task.go`, `store.go` payload key `script`: kind, fields, foreign-field and script-on-other-kind refusals, kind-change refusal, promote refusal | D1 |
| `handles.go`, `config.go`: letter `A` reserved | D1 |
| `actionguard.go`: writer rule, status rule, script check; `SetStatusPushed` refusal | D1 |
| `park.go`: parked release covers an action | D1, existing park rule |
| `actionguard.go` `checkRelease` and `stamp`; `draft.go`, `queue.go` `releases`; `replay.go` fields; `raddlefile.go` own-rewrite mark | D6 |
| `arrasrelease.go` kind test, `checkMovable` wording, `scopeChanged` script, `kindRank` and `kindName`, merge project carry | forced by D1 |
| `internal/actionconfig`, `configreg`, strictness test | D2 |
| `hubwide.go` and `configcli.go` guard | D2 |
| `stopclass` row, `hubgeom` key, overview table | D2; the two widened row texts are D6 |
| `yamlengine`, `configengine`: per-name shape for `--set` | forced by D2, whose accepted `--set` must reach a script's keys (the template names none) |
| `configcli.go`: `--print` help line dropped | forced by the help cap once the module name is added; the flag's own help still says it |
| `runlock.go`, `rename.go`, `checkActionLocks` | D9 |
| `layer.go`: layer `Action` and its weight | D9 |
| `actionview.go`, `render.go`, `view.go`, `board.html`, `ListMembersBrief` | D9 |
| hubview table, release, draft, remove | D9 |
| hubview Unpark, Park…, Edit…, After… on an action's row | forced: the new kind needs a row menu, and these are the existing generic forms |
| `boardcli` text, help and doc; `brieftask.go` | D1, D9; the shortened lines come from the no-growth limit |
| `checkAddedWaits`, `outermostOpenBeam`, `checkCycle`, `frontWaits`, `front.go` check | D3 |
| Both glossary files | D12 |
| `board-entry-types-spec.md` | D1 acceptance criterion |
| `overview.md`, `hub-view.md`, `weaving-glossary.md`, both `pattern/` files, length ratchet, tests | forced by the changes above |
| `events.go`: `script` and `operator_release` listed with their values in the event record | none (finding 2) |

**Goal points, and what builds each**

- **D1 without `holds`:** built. `holds` is absent, as the goal says. The guards on `running` read the stored status.
- **D2:** built. It has only `command`, `timeout_min` and `operator_release`; `replaces_lym` and `holds_landings` are correctly absent. The row is `operator` at both levels and closed to overrides.
- **D6:** built. That covers the release guard, the stamp with its script name, renewal at every release, and the return to draft. The dobby's check at a start is correctly absent.
- **D12:** built. The full line and its first clause match the decision, and both **entry** lines name an action.
- **D9, this part:** built, except for finding 1.
- **D3, writes of `depends_on`:** built, both the open-beam refusal and the cycle check.
- **No growth of `store.go`, `render.go`, `cli.go`:** met, all three shrank.
- **Exports (loader, `script` and stamp fields, waited-on reading):** built. `waitedOnBy` serves the README directly, and the hub view and static page through `viewEntry`.

**Findings**

1. **LOW, `scope`, `internal/boardengine/actionguard.go` (`checkActionLocks`).** The goal lets through slugs the board rewrites by itself on a running action, but a raddle filing's rewrite is refused.
   - `settleActions` receives `ownRewrite`; `checkActionLocks` does not, and excuses only slugs the write removed from the board.
   - `repointDependents` moves the wait from the run's entry to the filed parts while that entry stays on the board. `RunHolds` does not catch a plain `running` status, so the filing reaches the lock and fails.
   - Reach is narrow: a running action would need a wait on a raddle entry that is still open, for example one reopened after it was done. A done action has the same gap.
   - The new comment on `releasedFiling` calls every such move the board's own rewrite, and `doc.go` says the board's own strip and rename pass both locks but does not name this case.
   - Evidence: `actionguard.go` diff lines 685-710; `raddlefile.go` `repointDependents`; `board.go` calls to `settleActions` and `checkRunLocks`.

2. **NIT, `scope`, `internal/boardengine/events.go:21`.** `script` and `operator_release` were added to `eventValuedKeys`, so events print their old and new values. No goal point asks for this, and nothing forces it: without the change an event would still name both keys. It is harmless and useful as a trace of a release, so keeping it is reasonable.

**Tool calls (1)**

- `recordupsert.go`, `checkDiscussedPayload` and `checkOwnerPayload`: my context lacked them, and D1's "every field only another kind carries" depends on whether `discussed` and `owner_machine` can reach an action. An upsert cannot set `discussed` or change an owner, so there is no finding.

I created no throwaway repository.
