Task: check, through the fix-way-forward lens, that each refusal, next step, row and test this fix added can be carried out and makes progress.

no findings

- **Host-shell loop for a blocked Finalize:** `lym loom step --until-stop` is a way forward that can be carried out. The loop is armed for loom's step (`internal/loomcli/arm.go:516`). Its first child step runs whatever the status is, so it calls Finalize again on a blocked run (`stepUntilStop` in `internal/shedverbs/loop.go:416`). The loop start refuses only for a teardown mark, an envelope-less pid record or an undelivered envelope (`loopStartRefusal`, `internal/shedverbs/loop.go:562`). After a halt that the halted driver's waiter has already delivered, none of these holds.
- **Revival refusal:** it reuses the launch check's way forward ("start again", or narrow the grant), and both can be carried out before a resume.
- **New criterion rows:** the tier1 revival row and the tier0 blocked-Finalize row can each be reached from the state they name.

Calls made:
- `internal/loomcli/arm.go:505-530`, to confirm the loop is armed for loom's step verb. My context lacked the spec wiring.
- A grep of the waiter, loop and keeper start paths in `internal/shedverbs`, for checks made before a loop starts. My context lacked them.
- `loopStartRefusal`, to see what refuses a fresh loop. My context lacked it.
- A grep of `internal/shedverbs/loopwait.go`, to see whether an earlier loop's envelope is delivered and retired. My context lacked it.

I created no throwaway repository.
