## Fixed

- PATTERN.md headroom: shortened the `PATTERN-stencil-ownership` index line, so the file is 15561 bytes, under the 15564-byte line.
  The dropped detail is already in the entry's background file.
  Committed as `fix: shorten the stencil-ownership index line to fit the overview headroom`.

## Left

`lym gate test --gate darn-write` now reaches the tests and reports two failures.
The report does not list them, since no test ran then, and my PATTERN.md edit did not cause them, so I left both:

- `internal/boardengine` `TestMakeSketch/HeldTaskBecomesASketch` (`sketch_test.go:59`)
- `internal/boardengine` `TestTriageStrandGuard/MotifTaskOfAListedNote` (`triageguard_test.go:235`)

Both writes are refused for a `bug`/`enhancement` task on recipe `motif` with no `motif_reason`.
That is the refusal this branch adds, and these tests' setups predate it.
The likely fix is to give each setup a `motif_reason` or recipe `darn`, which is for the darn writer to decide.
