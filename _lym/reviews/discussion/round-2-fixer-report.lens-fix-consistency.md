```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked that the F27/F28 change set agrees with the sibling decisions, criteria and support log.

- LOW — Acceptance criteria, first tier0 line: "a letter written as a letter that the list lacks is refused (D1, D3)". D3 now leaves the list unset by default, and while it is unset "no letter is refused as unlisted". Read as written, this row has no list to test against. It should say "on a hub that sets the list", the way the tier1 walk row now says it. Evidence: D3, decision-record.md:72-74, and the criterion row the fix extended.
- LOW — `_lym/discussion/support-log.md:85`: "Letters in the hub's tracked default claude config, default `[A]`". D3 no longer has this default, and this support-log line was left as it was. The same file's line 55 says board-scope 5 (T7 skew) is "named in Open risks", but the fix deleted that bullet. Evidence: support-log.md:55 and :85, and decision-record.md D3 "is unset by default" with the Open risks bullet removed.

Everything else agrees with the change. That covers D1's legacy-number "counts as listed" sentence, D3's refusal sentence (now scoped by "once the hub sets the list"), D9's "one per distinct number", D12, the Constraints walk line, and both added entries on config-version-skew.

Tool calls:
- One grep of support-log.md and decision-record.md for `[A]`, "same commit", account_letters and Open risks. I had never read the support log, and I needed to check what else repeats the old default.
- No throwaway repositories were created.
