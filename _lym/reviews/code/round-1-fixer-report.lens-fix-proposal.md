```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1–F8) and build a concrete failing case for each. I made no further tool calls.

**1. LOW — F3's `first_seen` filter, `spend.py` read_file and the Section 7 filter (`start = min(s.first_seen ...)`).**
- The filter still misses a run whose earlier session was never read. `main()` skips any transcript whose mtime is before `cutoff` (`if newest < cutoff: continue`), and a skipped session has no `first_seen`.
- Case: a run's first session A ends on 12-01 and is skipped. Its later session B starts on 12-02, so `start` comes from B and the run counts as "started in the window".
- The report's claim at "Of the 409 runs whose writer made a code edit and whose first message falls in the window" is therefore true only for sessions the script read.
- The 409 and the other figures did not change after the fix, so nothing in the output shows whether the filter excluded anything.
- A fix that would hold regardless is to compare against the run's earliest read transcript timestamp, or to say in the report that the filter sees only transcripts modified since the cutoff.

**2. LOW — F1's report text in the Method section and Section 5.**
- The Method now says "Fork transcripts write cache at the one-hour lifetime and main sessions at five minutes". The script prints only that 154.2M of the 535.3M cache-write tokens are one-hour, and that none are in main sessions.
- That does not show every fork write is one-hour, and the fork-miss table prices each write at its own lifetime.
- The fixer did not check the sampled fan's fork and parent against the new Section 5 sentence "the forks write at the one-hour lifetime where the parent writes at five minutes". The only evidence is the aggregate.
- Suggested wording: "most fork writes are one-hour, none in main sessions", unless the sampled messages' `ephemeral_1h_input_tokens` is read for that fan.

**3. LOW — `_lym/landing/summary.md`, savings list.**
- The sentence lists Haiku (12.0%), reviewers (10.3%) and darn writer (8.1%) in that order, then says the fork miss "ranks third". The list reads as if the writer is third.
- Reorder it to match section 8: Haiku, reviewers, fork-miss, writer.

**4. LOW — F7's provenance sentence.**
- The text still says "In each of the three Code-Review fans sampled", but only one fan is now named and reproducible.
- The other two fans cannot be traced, which is the gap F7 raised.
- Either name them or say one fan was sampled in detail.

I tried to break F2 (uuid dedupe and window), F4, F5, F6 and F8, and found no failing case:
- The two copied orch transcripts get 24 and 26 compactions, which sum with the others to the printed 56.
- The F8 figure of about $151 comes from rows above $0.5 only, and the report says "about".

Tool calls: none.
