```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over the fix's change set.

**Findings left unchecked:** none. F2 and F8 are decision-class and were not part of the fix.

**LOW: `lym loom goto` help still says a running run is refused (F11's key)**
- **Changed text:** F11 rewrote `internal/shedengine/doc.go` to "Goto refuses a running run unless the recipe's GotoRequest.AdmitRunning admits it". F9 also changed how the loom admission holds its locks.
- **Stale twin:** the operator-facing `Long` text of loom's goto verb, around `internal/loomcli/cli.go:520`, still reads "goto moves a halted run only back, to a row at or before its current row … and refuses a running run." It also opens with "goto moves a halted run onto the row named by --to".
- **Why it is wrong:** loom arms `spec.GotoAdmitRunning = c.parkedGotoAdmission()` (`internal/loomcli/arm.go`), so a running, parked run is moved. The help never mentions that case, although `runfsm.ParkedWayForward` sends the operator to this verb.
- **Not affected:** the same sentence in `internal/battencli/cli.go:456` and `internal/shedcli/cli.go:109` is still correct, because neither arms the admission.

The other sets I reran were complete:
- **Verbs setting Park aside (F1):** `cancel --remove` goes through the same `cancelVerdict`. The remaining `Aside`/`Judge` sites are the two arm-side asides, two read-only views, and tender resume, which is F2.
- **`ParsePlanAhead` now wrapping `state.ErrDecode` (F10):** I saw only the matched lines of the `errors.Is(..., state.ErrDecode)` sites, not the call chains behind them. None of those lines is evidently fed by a plan-ahead parse other than the new one in `runread.go`.

Tool calls:
1. Grep for `Aside` literals and `Judge` callers: my context did not list every site.
2. Grep for plan-ahead read and parse sites and their tests: needed the full set for F10, F3 and F7.
3. Grep for goto "refuses a running run" wording: needed F11's twins.
4. Grep for park-mark and park-aside wording in docs: needed F13's and F3's twins.
5. Read loom's goto help, grepped `ErrDecode` matchers and the cancel verdict sites: none of the three was in context.
