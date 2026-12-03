Fixed all three comment-format failures in `internal/reportengine/timingwaits.go`:

- `WaitBatchWaiting` doc comment: broken at the sentence boundary instead of mid-sentence.
- `implementerStateRels` doc comment: split the over-long line into two sentences.
- `runWaits` doc comment: rewrote the wrapped list as shorter sentences, each under 120 characters.

Committed as `fix: break wrapped and over-long comments in timingwaits.go at sentence boundaries`.
`lym gate test --gate darn-write` then passed: tier1 ran 1800 tests and tier0 ran 178, none failed.

Left nothing unfixed.
