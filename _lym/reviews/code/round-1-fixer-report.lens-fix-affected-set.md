```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, rerunning the searches behind F1 and F2.

**Findings: none.**

- **F2:** I searched `_lym/landing/summary.md` for "cover" and "already" claims. Line 7 says a test or row is dropped "when another test already reaches the same behavior". It is a general framing that the corrected line 12 and the two bullets under it now qualify, so it is not stale. The remaining claims (lines 16, 22, 42, 43) are not part of F2's premise. Commit `c512a4160`'s message repeats the same wrong claim, but history is not rewritten, so I raise nothing.
- **F1:** The no-persist assertion sits in the "died driver" subtest, the only one that poisons the state. The "malformed status" subtest has an undecodable file, which a read gate cannot persist over. The removed standalone test's second subtest also covered only the poisoned file. The set is covered.

Unchecked: nothing.

Throwaway repositories created: none.

Tool calls:
1. `grep -n "cover\|already"` on `_lym/landing/summary.md`: my context held only the file as the fixer read it, and I wanted the search rerun on the edited text.
