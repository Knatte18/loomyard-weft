```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1, F3, F4 and F5 fix change set.

Findings whose set I left unchecked: none (F2 is decision-class and the fixer did not change it).

1. `LOW`. Changed text: `internal/creelengine/journal.go`, the new `failed` path in `writeLine` and the `doc.go` line "When the cut itself fails, every later write and day roll is refused until a restart."
   Summary: a torn last line can now come from a failed cut as well as a crash, but the sibling texts still attribute it to a crash alone.
   Evidence:
   - `journal.go:215`: "A torn last line left by a crash in the newest file is cut off".
   - `journal.go:257`: warning "cutting a torn last line left by a crash".
   - `fold.go:311`: "A torn last line of the newest file, left by a crash, is skipped with one Warn."
   - `fold.go:334`: warning "skipping a torn last line left by a crash".

   The restart that the new refusal asks for will therefore log that a crash left the line.

Checked and in agreement:
- The three fixed slugs appear only in the report table, its preamble and the index line, and the preamble and index match.
- No test asserts the old machine clash text. `machinemail_test.go:400` asserts only "id clash" and the sender. `outbound_test.go:526` covers the `receive.go` text, which did not change.
- `rotate` has two callers, `append` and `RollDay` (`pool.go:167`), and the guard inside `rotate` covers both. Resetting `w.day = ""` makes both retry.

Tool calls (all `grep`, no throwaway repository created):
- Searched the three slugs and the study name: my context did not show every reference to them.
- Searched the clash refusal texts and assertions: my context did not show the current set of siblings and tests after the reword.
- Searched users of the journal day, `rotate`, `writeLine` and the torn-tail wording: my context lacked `fold.go` and `server.go`.
