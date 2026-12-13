```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to move or cut.

1. **MEDIUM, D6 (Decisions):** D6's rationale argues against an alternative that was not chosen.
   - Evidence: "filtering them by date would break the delete of an idle pair's branch…". The spec's compaction rule says Decisions carry Decision and Rationale only, and rejected alternatives belong in the support log, which already has this as "Filter every push of tags origin lacks…".
   - Fix: keep the requirement (the push paths of tags origin lacks stay unchanged, and a pushed-back tag is deleted at the next attempt), shorten the rationale to the outcome, and leave the deliberation in the support log.

2. **MEDIUM, Open risks:** neither bullet is a question for the parent, but this section is what Discussion-Review raises to the parent.
   - The first bullet, report loss below twelve weeks, repeats what D1's template comment already states.
   - The second, `CleanupRemoteWarp` keeping a branch, is a consequence the design accepts.
   - Fix: move both into Constraints as stated consequences, or drop the first as a repeat of D1, and leave Open risks empty.

3. **LOW, Constraints:** "Observed on this hub on 2026-12-13: 2135 local … 2133 origin … oldest 2026-09" is a tally that goes stale and gives the plan writer nothing to act on. The support log's Turn 1 already holds it. Cut it from the record.

4. **LOW, Constraints:** the file-length bullet says "`housekeeping.go` (276 lines today)". That line count is a tally that goes stale. Drop the count and keep only the rule.

5. **LOW, Constraints:** the git-fetch auto-follow fact and the GitHub gc fact explain where the saving lands, which is rationale for the task, not a constraint the plan acts on.
   - Completeness check: neither carries a requirement, so moving them to the support log loses nothing.
   - Keep the `--force-with-lease` fact: D4 rests on it.

6. **LOW, Auto-mode assumptions:** all three bullets repeat what D1, Scope and D2 already say.
   - Fix: cut each to a pointer, for example "D1's default off, Scope's code-store exclusion and D2's owner gating are auto-picks (support log Q1 to Q3)", so each is said once.

7. **LOW, D3:** its last line ("A tag's date is its newest record commit…") repeats the Constraints bullet on lightweight-tag dating. Keep one of the two.

8. **LOW, Notes for the plan writer:** "D3's and D5's rules extend `internal/fabriccore/housekeeping.go`" repeats D3's "with its rule in `internal/fabriccore/housekeeping.go`". Cut it from the Notes.

9. **LOW, Acceptance criteria (consistency):** the D6 bullet opens "D6: no test; `Review:` …". The spec says a review criterion opens its bullet with `Review:`.
   - Fix: write it as "Review: D6 — the change leaves … unchanged", which keeps D6 as a whole word.

Other observation, outside the leanness lens: under D3, the first attempt takes a teardown lock, one try per slug, across a backlog of over a thousand slugs. Grouping the tags by slug before taking each lock is a hint for the plan writer.

No further tool calls were made.
