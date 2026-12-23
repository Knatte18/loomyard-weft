```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its siblings, docs and tests.

**Unchecked sets:** none. The F3 search turns up no remaining "lone number" statement, and the F6 docs already say `Card`/`Cards`. The findings' code consumers are all covered.

**Findings**

1. **LOW**: `RenumberResult` doc comment, `internal/planparser/renumber.go:89-90`, not updated.
   - It says `ProseMentions` holds lines with a reference that "has no faithful rewrite or wraps across a line break", plus table rows.
   - The fix adds three more sources: Card Index intent lines, a range word after singular `card`, and a reference followed by an unread joiner.
   - The `rewriteCardMentions` comment has the same gap. It says only "A reference with no faithful rewrite is kept whole", but the code now also keeps `uncertain` references whole.

2. **LOW**: the added sentence in `contracts/specs/loom-plan-spec.md` is garbled.
   - It reads "They also leave and report a reference in a Card Index line's intent, `to`, `through` or `thru` after the singular `card`, since a count may follow it, and a reference carried on by…".
   - The second item has no noun, so `to`, `through` and `thru` read as an apposition to "Card Index line's intent".
   - It should say something like "a reference with `to`, `through` or `thru` after the singular `card`".

3. **LOW**: `thru` is missing from two twins of that sentence.
   - Both help texts in `internal/loomcli/renumber.go` say `"to" or "through" after the singular "card"`.
   - `_lym/landing/summary.md` says "`to` or `through` after the singular `card`".
   - The code (`singularWordRangeRe`) and the plan spec include `thru`.

4. **LOW**: `contracts/specs/loom-plan-checks-spec.md:74`, the `dependency-undeclared` entry, does not mention the new singular rule.
   - It says the Intent names cards by forms such as `cards 2 to 4`.
   - Since the F2 fix, `card 1 to 3` names card 1 alone (`mentionedCardSpans`, pinned by the new `TestUndeclaredDependencies` row). The spec does not say so.

**Tool calls**
- A repository-wide grep for docs and comments about renumber references and `prose_mentions`: my context held only the files the fixer had read.
- `git diff` of the plan-checks spec and `loomcli/doc.go` since the merge base, plus a grep of `planparser/doc.go`: none of these changed sections were fully in context.
- A grep for consumers of the changed patterns and functions: needed to find callers outside the files already in context, such as `loomshed`.
