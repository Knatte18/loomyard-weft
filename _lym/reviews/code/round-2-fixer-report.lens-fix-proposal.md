```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the F1 change, challenging the reviewer's proposed split and test rows.

- **LOW**: `internal/battencli/inprocess_test.go`, the rows of `TestRunPassInProcess_APanicEndsThePassAlone`.
  The proposed rows leave F1's `panicking` flag half untested.
  Delete the `if !panicking.Load()` guard around `return code` and, reading the code, all the rows still pass.
  In the goroutine-panic row the body stays blocked, so `exited` never fires.
  In the own-goroutine row the body sends no code, and the no-panic row never sets the flag.
  F1's summary names "the select between the pass's exit and the catcher, with its panicking flag" as untested.
  A deterministic row looks impossible without a new seam: a body cannot observe that the catcher has stored the flag but not yet sent.
  So the fixer-report should say the flag stays uncovered rather than claim F1 closes it. No wrong behaviour ships.

I found nothing wrong or broken in the proposed split as carried out, going by the code and without running anything:
- The pass's record is still removed by a `defer` in `RunPassInProcess`, including when a panicked body never returns.
- `pass.stop` cancels the parent of the catcher context, so `endPassOnCancel` still ends the pass.
- `pass.ctx` is set on the body's goroutine before anything that reads it runs.
- The fixer's `release` channel, used instead of the proposed block on `ctx.Done()`, is needed for the "returns while the body still runs" row to mean anything.

No further tool calls, and no throwaway repositories created.
