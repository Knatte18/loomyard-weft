```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fixer's change set.

Findings whose set I left unchecked: none. F3 is the parent's decision and was out of scope.

1. **LOW**, the new `overridden` key (F10), `internal/peercli/cli.go` around lines 353-354. The `gaming` verb's long help still says it shows "the program that has it on as running" and never names `overridden`. A reader of the help gets no sign that gaming mode can be overridden while `running` names a program. `internal/peercli/doc.go` was updated to say so, and its twin in the help was not.

2. **LOW**, the new "Gaming mode has moved the farm to …" line (F9), `docs/gate-farm.md:175`, `_lym/landing/summary.md` (section "The window") and the `gamingLine` doc comment in `lymnet/farmserve/watchshare.go`. All three still describe the line as saying whether gaming mode "has lowered" or "lowers" the count. It can now also say that gaming mode moved the farm to other CPUs with the same number of threads.

The other sets agree with the change:
- **F4:** my grep found no `.limits` read or `Limits:` field left.
- **F11:** the grep turned up no further comment or doc line with the old empty-CPUs or redraw wording.
- **F12:** no other "gaming mode is kept" text remains.
- **`_lym/landing/summary.md`:** its statement that a chosen count holds until the program ends is now true. Step 6 ("wait a minute") was left on purpose, as the review's F5 fix asks.

Tool calls:
- Grep for the old wording across `lymnet`, `internal/peercli`, `cmd/lym`, `docs` and `PATTERN.md`: my context held only parts of these.
- Grep of `internal/peercli/cli.go` for the `gaming` help and the output keys: the file was not in context.
- Grep of `_lym/landing/summary.md` and `docs/overview.md` for gaming and thread-count text: neither was in context.
- Read of the rest of the `gaming` help and of `summary.md` from line 22 to the end: the greps showed only parts of them.

I created no throwaway repository.
