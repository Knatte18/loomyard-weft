```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1 change (`runPassInProcess` split in `internal/battencli/inprocess.go`, and `inprocess_test.go`).

No wrong result and no broken caller. `RunPassInProcess` keeps its signature. `pass.stop` cancels the parent of the body's context, `end` still runs before `stop`, and `pass.ctx` is set on the body goroutine before anything reads it.

- **LOW**, `inprocess_test.go`, `TestRunPassInProcess_APanicEndsThePassAlone`: no row drives the `panicking` flag branch, which F1's summary names as untested.
  - Removing `if !panicking.Load()` and the `recovered = <-panicked` after it, so an exit always returns its code, leaves all three rows passing. In the goroutine row the body is blocked, so only `panicked` is ready. In the body-panic row `exited` never receives.
  - The injected body cannot observe the flag or hold the catcher between `Store` and the send without another seam. The fixer-report should say this branch stays untested, not report F1 as closed whole.
- **LOW**, `inprocess.go`, `RunPassInProcess`, the comment "Deferred here, so the record of a pass that panicked is removed although its body never returns": the body of a panicked pass may return later. The case is that it has not returned when `RunPassInProcess` does.

I made no tool calls and created no throwaway repository.
