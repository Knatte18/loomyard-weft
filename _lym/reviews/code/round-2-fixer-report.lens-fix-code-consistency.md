```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change agrees with its surroundings and covers everything the finding named.

Unchecked sets: none. F1 is the only finding, and its premise is one site (`RunPassInProcess`) rather than a set of sites under one key.

1. **LOW**: the comment `// Deferred here, so the record of a pass that panicked is removed although its body never returns.` in `internal/battencli/inprocess.go`, `RunPassInProcess`.
   - It says the body of a panicked pass never returns, but the code does not guarantee that.
   - A panic on the body's own goroutine ends the body. A panic in a goroutine the body started leaves the body running on a cancelled context, and it may return later; `runPassInProcess` only stops waiting for it.
   - "Without waiting for its body", which the doc comment of `runPassInProcess` already uses, is what holds.

2. **LOW**: the new test `internal/battencli/inprocess_test.go` leaves one part of F1 uncovered, the `panicking` flag.
   - F1's summary names "the select between the pass's exit and the catcher, with its panicking flag" as untested.
   - No row makes `exited` arrive while `panicking` is set. Removing the `if !panicking.Load()` branch so that `case code := <-exited` returns `code` would still pass the two panic rows: one never returns before release, and the other never sends on `exited`.
   - I found no deterministic way to drive it: nothing observable lies between the flag's `Store` and the send. F1's proposed rows do not drive it either, so the fixer-report should say the flag is left untested rather than imply full coverage.

The rest agrees:
- The defer order (`pass.end` before `stop`) is as before.
- `pass.ctx` still carries the catcher.
- `pass.stop` cancels an ancestor of that context, so `endPassOnCancel` still ends the pass.
- The doc comment of `RunPassInProcess` still holds, and its signature is unchanged, so callers and the docs that name it need no change.

Tool calls: none. No throwaway repositories created.
