```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1–F7).

**Findings**

1. **LOW**, `accountverbs.go`, `AccountOverview` doc comment ("It warns … when none registered is one the hub's letters map to"): the comment claims more than the code does.
   - The F4 proposal gates the warning on `letters.listed != nil`.
   - Take no list and a registry holding only number 27, which no letter maps to by default. `hubLetters` is empty, `candidates` is empty, `[27]` is still shown and `NextReason` is the new "no registered account is one the hub's letters map to", but no warning is added. A `claude.account_numbers` map that points every letter at unregistered numbers does the same.
   - The comment should limit that clause to a hub that sets `claude.account_letters`.
   - The wording in `doc.go`, `overview.md` and `claude-accounts.md` ("none registered is the hub's") still holds, since with an empty list those docs count every registered account as the hub's.

2. **LOW**, `docs/reference/claude-accounts.md`, the rewritten line "and a warning row says when no account is registered, none registered is the hub's or a retired account key is still set.": by my hand count it is about 121 characters of text, over the under-120 line limit.

I built no failing case for the other proposals as carried out (F1, F2's wording, F3, F5, F6 and F7).

Tool calls: none; the context held what this lens needed. I created no throwaway repositories.
