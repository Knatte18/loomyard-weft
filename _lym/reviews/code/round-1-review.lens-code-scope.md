```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record has only `## Goal`. It has no `Added after Discussion` entries.
- **G1:** Let a hub define a recurring task that the dobby files once each period, such as weekly upkeep.
- **G2:** Build the support only, and file no recurring task with it (operator, 2026-12-14).

**Per change**
- **C1:** the boardengine `recur` and `recur_filed` fields, which add:
  - the `Task` fields, `normalizeTask` clearing, payload key, replay fields and `BriefTask.Recur`;
  - `checkRecur` in `validateWrite`;
  - the period constants and `recurPeriodKey`.

  Traces to G1.
- **C2:** `Board.FileRecurring` and `fileRecurringTask`, with `recurDue` and `recurringTaskFields`. Traces to G1.
- **C3:** `raddleFiled` renamed to `releasedFiling`, and the critical-section doc line. Forced by C2, which returns the same release result.
- **C4:** dobbyengine `Deps.FileRecurring`, the `fileRecurring` step with its once-a-minute bound and log line, the call in `tick`, and the doc.go paragraph. Traces to G1, "the dobby files".
- **C5:** the beamcli `hubFileRecurring` seam, wired to the prime's dobby in `dobbydeps.go`. Traces to G1.
- **C6:** `triageNotes` leaves out recurring notes. Forced by G1: without it the triage could turn the note itself into a task.
- **C7:** boardcli changes:
  - `upsert` `Use` line and Long entry for `recur`;
  - `recurs &lt;period&gt;` in `--text`;
  - doc.go lines for `recur`.

  Trace to G1, since this is how a hub defines the note.
- **C8:** the cli.go Long cuts:
  - the `run_settings` text is rewrapped;
  - the `owner_machine` and `beam` lines move out of Long into `boardcli/doc.go`;
  - the cli.go ratchet entry drops from 1529 to 1527.

  Forced by C7 through the Long byte cap that `cmd/lym/clitree_test.go:280` enforces.
- **C9:** `StatusDone`, `IsDoneStatus` and `isDone` move from store.go to task.go, and the store.go ratchet entry drops from 1155 to 1148. Forced by C1, whose store.go lines must fit the file-length ratchet. The moved code is unchanged.
- **C10:** dobbyengine/doc.go rewraps five unrelated bullets onto single lines. These joins are forced by C4:
  - the file was 1000 lines at the base and is 1000 lines now, which is the PATTERN-file-length cap;
  - the C4 paragraph adds 5 lines, and the joins remove exactly 5.
- **C11:** board-tidy stencil line saying never remove a recurring note. Forced by G1: the existing rule to remove a note whose work landed would otherwise delete a recurring note.
- **C12:** the docs/overview.md paragraph on recurring notes. Forced by G1, since the overview describes the dobby's board behaviour.
- **C13:** the two `recur_test.go` files. Forced by C1–C4.

**Per decision**
- **G1:** built by C1, C2, C4, C5 and C7.
- **G2:** honoured. No hunk adds a recurring note or seeds `recur` on any entry, hub config or fixture outside tests, so nothing is filed by this change.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and every goal point is built or honoured.

**Tool calls**
1. `wc -l` of `internal/dobbyengine/doc.go` at HEAD and at the base, plus a ratchet grep. My context did not show whether that file sits at the 1000-line cap, and that decides whether the unrelated rewraps are forced.

**Throwaway repositories created:** none.
