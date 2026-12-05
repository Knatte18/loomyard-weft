No findings.

`restartOnTurnEnd` and `strandNotLive` are the only two sites that compare `next.Strand` with `st.Strand` after an `OrchRestart` func returns; both are covered.
Throwaway repositories created: none.
Tool calls: 1, a grep across `internal` for `previousStrandGUID`, `next.Strand`, `relaunched` and `restart of the orch`.
