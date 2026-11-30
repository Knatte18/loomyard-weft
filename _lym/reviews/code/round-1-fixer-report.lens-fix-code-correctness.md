```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (lens fix-code-correctness).

**BLOCKING: `internal/farmserve/serve.go`, `readerUntilDone` and `Run`'s doc comment (F27).** When the context ends, the read returns `io.ErrClosedPipe`, not the context's error.

- The new code is `context.AfterFunc(ctx, func() { reader.CloseWithError(ctx.Err()) })`, which closes the **read** end with the error.
- In `$(go env GOROOT)/src/io/pipe.go:108-114`, `readCloseError` returns the supplied error only when `rerr == nil && werr != nil`. Closing the reader sets `rerr`, so a pending or later `Read` on that reader returns `ErrClosedPipe`.
- **Concrete case:** `lymfarm serve` run by hand with no input, then SIGINT. `DecodePairing` returns `farmwire: decode the pairing: io: read/write on closed pipe`, and `errors.Is(err, context.Canceled)` is false.
- This contradicts two sentences the fix added:
  - `Run`: "an error wrapping ctx's error when ctx ends before the pairing is read".
  - `readerUntilDone`: "reads fail with ctx's error once ctx ends".
- The interrupt itself works: the process does exit.
- **Sound change:** close the write end instead, `writer.CloseWithError(ctx.Err())`. That sets only `werr`, so the reader returns the context's error, and the deferred `reader.Close()` still releases the copy goroutine.
- No test covers this path, so nothing in the gate run could catch it.

I found nothing else. I traced the other changed paths and their callers (`Held`/`liveListener`, `startFarmListener`/`awaitFarmListener`, `ensureFarmToken`/`readFarmToken`, `keepFarmServer`, the install program, `loadPairings`, the pid-file removal and the added tests) and found no wrong result or broken caller.

Tool calls (1 of 6):
1. Read the `read`, `closeRead`, `closeWrite` and `readCloseError` section of `$GOROOT/src/io/pipe.go`; my context did not hold the standard library source.
