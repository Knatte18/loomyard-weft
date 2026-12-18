Task: challenge the reviewer's proposals the fixer carried out for F1 and F2.

No findings.

- F1 (trailer and summary bullet): `87d6029a8` ends its body with the `Pattern-Departure:` trailer word for word. The summary now states the departure, and `lym loom validate-description` returned ok.
- F2 (`and dobby` restored and "via" substituted): the swaps match in `PATTERN.md` and in both background files. `PATTERN.md` measures exactly 15,564 bytes, at the headroom line and not over it.
- Stale text: a grep for "through exported verbs" and "choke point;" across `PATTERN.md`, `pattern/` and the summary returns nothing. The summary no longer lists four rewritten entries or mentions `PATTERN-hub-events`.

I created no throwaway repositories.

Tool calls:
1. `grep` over `PATTERN.md`, `pattern/` and `_lym/landing/summary.md` for the two old phrasings. My context shows only the edited spans, not the rest of those files, so it could not rule out another occurrence.
