```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes in `AccountOverview`, `ShowAccounts` and the test helper.

**Each function or branch, the case I ran, and the result**

1. `AccountOverview` filter (`accountverbs.go:287-291`):
   - **List empty, accounts 1 and 2 registered:** `listed` is nil, so `hub` is [A, B] and both accounts are kept. Correct.
   - **List [A], accounts 1 and 2:** `hub` is [A]. Account 1 gets [A] and is kept; account 2 gets [] and is skipped. Correct.
   - **List [A, B], with `account_numbers {B: 1}`:** account 1 shows as `A, B [1]` and account 2 is skipped. Correct.
   - **List empty, account 27 registered:** it has no letter, so it is kept as `[27]`. This matches the board entry, which keeps every registered account while the list is empty. Correct.
   - **List [A], with `account_numbers {A: 3}`, accounts 1 and 2:** both are skipped, so `Accounts` is empty and there is no warning. `hubCandidates` finds no candidate, so `NextReason` is "no registered account holds a login" even though accounts 1 and 2 are logged in. The empty table is what the board entry asks for. The misleading reason is older than this diff, but now it is the only account row the README or the beam window shows. See finding F1.
   - **No account registered:** there are no forecasts and the no-registration warning appears. Correct.
   - **Error paths:** the diff does not change them.
2. `ShowAccounts` letter-map line (`accountverbs.go:201`, which now always appends `hubLettersText`):
   - **No accounts, list empty:** "the hub has no letter whose account number this machine registers; no account number is registered on this machine". The old code printed only the second clause. The new line is correct, just longer.
   - **List [A], accounts 1 and 2:** "the hub's letters map to A on 1; the registered numbers are 1, 2". Correct.
   - **List [A] with A mapped to 3:** "A on 3; the registered numbers are 1, 2". Correct.
3. `ShowAccounts` marker for an account no hub letter maps to (`accountverbs.go:205-206`):
   - **List [A], account 2:** it shows as `[2]`, the admission is replaced by the marker, and "blocked until" is still printed. Correct.
   - **List empty, `account_numbers {A: 2}`:** `hub` is [A, B] and both map to 2. Account 1 has no letter and is marked as one no hub session runs on. That is true: `auto` cannot pick it (`hubCandidates`), and the legacy setting "1" reads as A, which maps to 2. Correct.
   - **Unlinked account under an active usage limit:** the marker shows and "blocked until &lt;time&gt;" is still printed. Correct.
4. `listHubLetters` (`accountverbs_test.go:33-36`): `template.yaml:20` holds `account_letters: []`, so the replace applies. Correct.

**Findings**

- **F1.** Severity LOW, class `design`, location `internal/shuttleengine/claudeengine/accountverbs.go:288-303`.
  - **Summary:** when every listed letter maps to an account number the machine does not register, `AccountOverview` now returns no account rows and no warning. The only account line left in the README and the beam window is the "next auto" row, with the reason "no registered account holds a login". That reason is false when the registered accounts are logged in, so the operator sees no accounts and a wrong reason.
  - **Evidence:** `accountpick.go:75-76`, where `nextAutoPick` gives that fixed reason whenever no candidate is found; `accountletters.go:130-143`, where `hubCandidates` leaves out every account no letter maps to.
  - **Fix:** in that case, add a warning that names `hubLettersText`, so the reader learns that the hub's letters map to no registered number.

I made no tool calls and created no throwaway repository.
