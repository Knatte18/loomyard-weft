Fixed:

- `internal/driftengine/verify.go:733` wrapped comment break:
  rewrote the two lines of the `changeTime` doc comment as two whole sentences.
  Commit `4a6db871a`, `fix: wrap the change-time comment at sentence boundaries`.

Left: nothing.

`lym gate test --gate darn-write` after the edit: tier1 674 passed, 0 failed; guard tier0 166 passed, 0 failed.
