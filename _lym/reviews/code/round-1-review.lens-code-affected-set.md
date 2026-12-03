```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked everything outside the changed lines that the diff's changes reach.

**Per change, the set found, covered or not:**

1. **`refusal` now wraps the new `refusalUntil`** (`forecast.go`). The signature and return values are unchanged. Callers:
   - `accountadmit.go:36` (`AdmitAccount`): covered, unchanged.
   - `pickorder.go:157` (`orderCandidates`): covered, unchanged.
   - Existing tests reach both through the public verbs: covered.
2. **`refusalUntil` is new and has one caller**, `accountverbs.go:206` (`ShowAccounts`). Covered.
3. **What `ShowAccounts` prints as "blocked until"** changed from the stored `BlockedUntil` to the end of the current refusal. Readers of that line:
   - `accountverbs_test.go:379-385`: the live-block row, where the block's end is the same under the new rule. Covered.
   - `accountverbs_test.go:496-518`: the "blocked until none" rows. Covered.
   - The new rows at :446 and :455. Covered.
   - `docs/reference/claude-accounts.md:283` still says show prints "the time a usage limit blocks it until". **Not covered** (finding 1).
4. **Other readers of the stored `BlockedUntil`** are untouched, and each shows it only while it holds:
   - `accountadmit.go:61-62` gates on `candidate.blocked(now)`.
   - `accountUsageOf` gates on `forecast.blocked(now)` (`accountadmit.go:98-99`). It feeds `overviewaccounts.go:35`, `hubgeom/beammodes.go:348` and `boardengine/beammodes.go:433`.
   - `accountrenew.go:137` prints only when `!hasHeadroom`, which means a live block.
   - `pickorder.go:158` sorts by `blockedUntil` only among blocked candidates.
   - The diff needs no change in any of these: covered.
5. **Doc comments:** the `ShowAccounts` doc at `accountverbs.go:150-151` and `doc.go:165` were updated in the same diff. Covered.
6. **Repository rules:**
   - No declared PATTERN changes.
   - The commits carry no `Pattern-Departure:` or `Loosened-Check:` trailer.
   - No stencil or spec describes this output, and `docs/reference/claude-accounts.md` is the only doc that does (item 3).

**Findings:**

1. **MEDIUM, class `consistency`.**
   - Location: `docs/reference/claude-accounts.md:283`
   - Summary: the reference doc for `lym claude account show` still says it prints "the time a usage limit blocks it until". After this diff the time is the end of the current refusal: a live block's end, or the reset of the five-hour or seven-day window that refuses, and `none` under the fallback cap. The diff leaves this doc wrong, and the rubric expects such a doc to be updated in the same diff.
   - Evidence: `docs/reference/claude-accounts.md:282-283`, against `accountverbs.go:206-212` and `forecast.go:230-256`.

**Tool calls:**
1. A grep for "blocked until" across .md, .go, .tmpl and .yaml files: the context had no search of docs, stencils or fixtures.
2. A grep of the switch and machine-usage tests plus the docs for `account show`: this confirmed those test hits read the stored record, not the show output, and found the reference doc.
3. A read of `docs/reference/claude-accounts.md:276-292`, plus a check for trailers in the range's commit messages: I needed the doc's wording, which the context lacked.

I created no throwaway repository.
