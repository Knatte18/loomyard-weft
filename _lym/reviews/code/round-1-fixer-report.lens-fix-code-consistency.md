```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

Sets left unchecked: none. F1 (hand-written records), F3 (readers of a stored class that reach `Settle`), F4 (filter-link sites), F8 and F14 (doc twins), and F12 (readers of the run list) were searched or read in context.

**MEDIUM: `haltDetail` and `haltKind` in `internal/hubview/inbox.go`, with the `waits` sentence in `docs/hub-view.md`**
A halt the batten run itself recorded now reads as a wait by design and loses its chase time.
- `readRuns` passes `records.Child` to `readHalt` even when the run is halted at one of batten's own rows. `records.ChildFound` may then be false, or the child may not be the halted record.
- Batten records halt facts on its own status file (`internal/battencli/drive.go:391`), and `readHalt` never reads them.
- Such a halt was already misread, as `unnamed` under "Halts others settle" with a chase time. It now shows `waits at <row>` with no settler and no chase, although a class is recorded.
- This rests on reading the code, with no test run.

**LOW: comments that no longer hold for a no-class halt**
- `InboxItems`: "Any other halt is another settler's."
- `KindHeldHalt`: "a halt another settler holds, the orch or lym".
- `OperatorCount`: "every item but a halt another settler holds".
- `InboxItem.ChaseAfter`: "zero for any other kind". It is now also zero for a wait, which is listed under `KindHeldHalt`.

**LOW: comments that no longer cover the prime's sessions (F12)**
- `internal/hubview/runs.go`, `AskingSession`: "a session of a run that waits on a dialog".
- `internal/hubview/hub.go`, `ReadRuns`: "reads the hub's runs". It now also returns the prime's sessions entry.

**LOW: `_lym/landing/summary.md`, `hubs` panel bullet (F14)**
It says the 4×2 tile "keeps the counts and drops the run lines". The tile now drops the path lines too, and `docs/hub-view.md` was updated to say so.

Tool calls:
1. Grep over `docs`, `internal/hubview`, `internal/viewcli`, `internal/viewconfig`, `internal/configreg` and the summary for twins of the changed statements. My context held only parts of the design spec and none of these searches.
2. Read `internal/hubview/doc.go` and `hub.go`, and grepped for `stopclass.Settle`/`Decide` callers and for hand writes in the view's tests. My context did not hold the two files or those search results.
