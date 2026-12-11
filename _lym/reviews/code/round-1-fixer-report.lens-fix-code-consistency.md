```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its callers, tests, docs and cross-references (fix-code-consistency lens).

Findings whose set I left unchecked: none. I reran the F4 claim search, the F2 search for every caller and test of `unrecordedStopError`, and the F1 search for every reader of the envelope's `kind`.

- **LOW**: `contracts/stencils/shed/shed-template-driver.md:75` and `:82` are now stale.
  - Changed text: the empty `kind` the fix gives an unrecorded stop's envelope, at `internal/shedverbs/loop.go` (`res.full["kind"] = ""`) and `internal/shedverbs/loopwait.go` (`step["kind"] = ""`).
  - Summary: the prompt driver's stencil still describes a loop error envelope's `kind` as one of six values, and its no-kind bullet names only "an unseeded run-id, an unsupported verb".
  - Evidence: line 75 reads ``The error envelope carries `kind`, one of six values, plus `transient`, `trace_file` and `envelope_path`, and its `loop.stop` is `error` or `interrupted`.`` Line 82 reads ``No `kind` (an unseeded run-id, an unsupported verb): always escalate``.
  - Impact: escalation still holds, because the bullet's rule escalates any envelope with no kind. A reader of line 75, though, would not expect a loop stop with `loop.stop: interrupted` and no kind.
  - The Go driver reads `kind` straight from JSON (`internal/sheddriver/driverules.go:95`) and hands it back at `:291`, so the Go side agrees.
- **LOW**: the dead-loop paragraph of the package doc, `internal/shedverbs/doc.go` around line 115, now leaves out F3's change.
  - Changed text: F3's `obj.Detail = "error: " + errText + "\n" + detail` in `loopExitStop`.
  - Summary: the paragraph's `loop.detail` sentence still lists only the loop log, the in-flight child, how the loop ended and a stderr excerpt. The fix's own doc line in that paragraph says only "A failed write makes the stop a hard one, with no kind."
  - Evidence: `// loop.detail names the loop log, the in-flight child, how the loop ended and an excerpt of the child's stderr.` is unchanged. The `loopExitStop` comment does now say "loop.detail opens with that error", so the function comment and the package doc disagree.

Everything else checked agrees:
- The doc.go and comment claims were reworded at every site a grep for "opens with the write" finds.
- Both callers of `unrecordedStopError` (`loop.go:315`, `loopwait.go:693`) and both tests' `wantSuffix` match the new order.
- No other `.go` or `.md` outside `_lym` carries the message text.

No throwaway repository was created.

Tool calls:
1. Grepped `internal`, `contracts` and `docs` for the F4 claim phrasing and the `unrecordedStopError` text, to rerun the F2 and F4 set searches.
2. Grepped `contracts`, `internal/sheddriver` and the shedverbs doc for readers and descriptions of the error-kind set. My context had none of the stencil and driver lines beyond the review's citations.
3. Grepped how `internal/sheddriver` fills a stop's `kind`, and read stencil lines 76-84. I needed to confirm no reader derives `kind` from `loop.stop`, and my context lacked the stencil's kind bullets.
