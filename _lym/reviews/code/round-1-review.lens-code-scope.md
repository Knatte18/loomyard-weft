```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points** (decision record alone; no `Added after Discussion` entries)
- **G1:** rewrite every number of a range or list reference.
- **G2:** rewrite card numbers in table cells.
- **G3:** report in `prose_mentions` any reference the verb cannot rewrite.
- **G4:** cover `cards N to M`, comma lists mixed with ranges, and table cells in the verb's tests.

**Changes to goal points**

| Change | Traces to |
|---|---|
| `numberListPattern`, `cardMentionRe` and `mentionNumberRe` accept `to`, `through`, `or`, `&` (`renumber.go:701-710`) | G1 |
| `blankWrappedMentions`, `changesNumberIn` and the masking of skipped lines (`renumber.go:738-811`) | G3 |
| `tablecells.go`, and the cell spans merged into `rewriteCardMentions` | G2 for card columns, G3 for unclear cells |
| `cardMentionSpans` extracted and used in `cardorder.go` | Forced: one hyphen rule for two callers |
| `dependency-undeclared` now reads word ranges | Forced: it already shared the changed pattern. The checks spec, the summary and a test row carry it |
| `insert-card` behaves the same way | Forced: it shares the renumber code |
| `listedRow` and `listedPlanFiles` | G4 |
| Row in `TestUndeclaredDependencies` | Forced by the shared pattern |
| Plan spec, checks spec, verb help, both `doc.go`-level texts and doc comments | Forced |

No change traces to nothing, so there is no unrequested scope.

**Goal points to changes**
- **G1:** built for the listed joiners only; see finding 1.
- **G2:** built for columns headed `Card` or `Cards`, and partly reported elsewhere; see finding 2.
- **G3:** built for wrapped references and unclear cells, with the gaps in findings 1 to 3.
- **G4:** built. All three named forms are in `listedRow`, which drives `RemoveCard`.

**Findings**

1. **MEDIUM, scope, `internal/planparser/renumber.go:704`:** a list joined in a way the pattern lacks still has its head rewritten and its tail left wrong, with no report.
   - After a comma the pattern allows only `and` or `or`. Removing card 3 turns `cards 4, 5, & 6` into `cards 3, 4, & 6`.
   - `cards 4/5` becomes `cards 3/5`, and `cards 4 and/or 5` becomes `cards 3 and/or 5`.
   - This is the silent half-rewrite the entry reports, and G1 with G3 asks for a rewrite or a `prose_mentions` line.
   - Evidence: `renumber.go:704`, and `renumber.go:835-866`, where `kept` is set only for a matched reference that does not map faithfully. I traced this by reading and did not run it.

2. **MEDIUM, scope, `internal/planparser/tablecells.go:85-88`:** a lone card number under a header that does not say card is neither rewritten nor reported.
   - A column headed `Depends on`, `After` or `#` holding `5` keeps the old number after card 3 is removed, and the envelope is silent.
   - G2 with G3 asks for card numbers in table cells to be rewritten or reported. The spec and the summary state the exclusion as the writer's own choice, and no added entry licenses it.
   - Evidence: `tablecells.go:85-88`, `contracts/specs/loom-plan-spec.md:304`, and the "Design decisions" section of `_lym/landing/summary.md`.

3. **LOW, scope, `internal/planparser/renumber.go:740-743` and `752-754`:** bare references in a Card Index line's intent text are skipped, neither rewritten nor reported.
   - An index line reading `… — runs after cards 4 to 8` keeps stale numbers silently.
   - The skip predates this diff, but G3 covers any reference the verb does not rewrite, and the help says references are rewritten "in the overview and every card file".
   - Evidence: `renumber.go:893-900`, and `renumber_test.go:317`, where delta's index line names `card 3` and "remove in the middle" expects it unchanged and unreported.

**Tool calls:** none. No throwaway repository was created.
