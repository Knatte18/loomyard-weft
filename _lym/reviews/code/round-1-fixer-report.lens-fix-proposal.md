```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out. Cases below are traced by reading; I ran nothing.

1. **LOW**, `unjoinedTailRe` in `internal/planparser/renumber.go` (F1 proposal): the `then`, `plus` and `until` joiners also match ordinary prose, so a plain reference that used to be rewritten is now only reported.
   - `After card 4, then 2 commits land.`, removing card 3: the tail `, then 2` matches, `changesNumberIn` holds for 4, and `card 4` stays stale with a `prose_mentions` line. The same happens with `card 4, plus 2 new tests`.
   - Through the `\s*` before those words, `card 4` ending one line and `plus 3 helpers` opening the next is treated as a wrapped reference.
   - Nothing goes stale silently; the cost is extra hand checks.

2. **LOW**, the `RenumberResult` doc comment in `renumber.go` (F7 and F1/F2 proposals): it is now stale.
   - It says `ProseMentions` holds references that have "no faithful rewrite or wraps across a line break", plus table rows.
   - A Card Index intent such as `after card 3` has a faithful rewrite and is now listed there. So are singular `card 5 to 3` and unjoined-joiner references.
   - F7's proposal asked only for the `renumberReferences` comment to be updated.

3. **LOW**, the new sentence in `contracts/specs/loom-plan-spec.md`, noticed outside my lens: "They also leave and report a reference in a Card Index line's intent, `to`, `through` or `thru` after the singular `card`, since a count may follow it, and …" reads as if the verbs report the words `to`, `through` and `thru`. It should say "a reference with `to`, … after the singular `card`". Both help texts in `internal/loomcli/renumber.go` have the same construction (`"to" or "through" after the singular "card"`) and leave out `thru`.

I found no breaking case for the F3, F4, F5, F6 or F8 proposals.

Tool calls: none. No throwaway repository was created.
