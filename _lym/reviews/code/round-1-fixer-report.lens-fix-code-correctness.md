```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the review fixes (lens `fix-code-correctness`).

**LOW:** `internal/boardengine/recur.go#recurringTaskFields` / `motifreason.go`. The F3 fix covers only a recurring note that states a reason; without one, the refusal still tells the reader to upsert a slug that does not exist.

- **Input:** a `bug` note with `recur`, recipe `motif` and no `motif_reason`, which the board accepts because the check only counts tasks.
- **Path:** `FileRecurring` copies no reason, `checkMotifReasons` refuses the write, and the prime dobby's session is not a run agent.
- **Result:** the refusal says `lym board upsert '{"slug":"<note>-<period>","motif_reason":...}'`. That task was never written, so the upsert cannot set a reason on it. The step that works is setting `motif_reason` or recipe `darn` on the note.
- **Evidence:** F3's issue text names this exact defect ("The refusal tells the reader to upsert the filed slug, which does not exist"). `fileRecurringTask` returns the refusal wrapped only with `recurring note %q`.

I found no other correctness problem in the changed code:
- `checkTriageStrand` runs before `checkMotifReasons` (`board.go:245` and `:292`), so the triage agent gets the triage refusal, including the prime's slug-free one.
- `FileRecurring` has one production caller, the prime dobby's, so copying `motif_reason` does not meet the stricter run-agent refusal there.

Tool calls:
1. Grep for `FileRecurring` callers and `board.go:270-294`: my context lacked the callers and the order of the checks.
2. `dobbyintake.go` and `dobbydeps.go` around the recurring wiring, plus the guard call lines in `board.go`: my context lacked the session that files recurring tasks and where the triage guard runs.
