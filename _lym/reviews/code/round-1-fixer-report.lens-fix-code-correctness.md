```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed.

**1. MEDIUM — `internal/viewcli/runs.go` `readHalt` (F7): a halt that appended no entry at the same row still shows the earlier halt's facts.**
- The new guard checks only `newest.Producer == child.CurrentProducer` and `newest.Halt != ""`.
- Input: Code-Review halts `Stuck` and the Go driver records facts (`operator-step`). The run resumes and the producer then returns an error. `appendHistory("")` with `outcome == ""` appends nothing, and `persistFailed` leaves the child `failed` at Code-Review.
- `runfsm` counts `StateFailed` as `Halted` (`internal/runfsm/state.go:98`). `readHalt` therefore returns the old class, count, cause and `Since`, and the inbox files it as the operator's.
- A `Restore`-refused precondition halt at the same row does the same: `shedengine/run.go` `restoreUnderRunLock` persists `blocked` with `st.History` unchanged.
- The new doc comment says a halt "that left no entry, has an empty class", which the code does not hold.
- The `failed` case closes by taking facts only when `child.State` is `blocked` or `awaiting`, the states for which `haltEntryIndex` records facts on an entry. The same-row precondition case needs a separate check or an explicit limitation.

**2. MEDIUM — `internal/hubview/inbox.go` `haltDetail` (F8): a failed or unrecorded halt now reads `waits at <row>`, as a wait by design.**
- Input: a child in `StateFailed` after a producer error, with no earlier entry at that row. The class is `""`, so the line says `waits at Webster` under "Halts others settle". Before this change it read `halt at Webster, halt 0 there`.
- The same applies to any halt whose facts were never recorded. `RecordHaltFacts` has only the two Go-driver callers (`internal/loomcli/drivewiring.go:414`, `internal/battencli/drive.go:391`), so an LLM-driven child's blocked halts all read `waits`.
- A crash reported as a wait is wrong. A neutral text for a non-`awaiting` halt (such as `halt at <row>`) would avoid it. `Halt` does not carry the child's state today.

No other correctness findings in `filterURL` and its three callers, the in-flight skip, the prime-session entry and `readAsking`'s new signature, the overdue and clamp branches, `stopclass.Known`, the compact hubs template, or the changed tests.

Tool calls:
- `grep` of `runDirRoot` and `DriverLLM` in `shuttleengine` and `shedrun`: my context showed neither where the prime's run records sit nor that an LLM driver exists.
- `grep` of the `Halted` rule in `internal/runfsm/state.go`: my context showed only the `Cancelled` rule, not which child states count as halted.

No throwaway repositories created.
