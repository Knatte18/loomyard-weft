---
round: 1
focus:
  - "Any language combination: in internal/gatecli/tierlanguage.go (deriveTierShares, joinShares), which scope-level fields besides the per-tier shares come from one part only, and are they right for the other languages' tiers? Settle this for a hub with three or more languages, with and without a Go row, with gate.scoper naming each in turn, in computed, --base and --card form."
  - "The five per-file rules and their order (inert, declared input, placed, source of another hub language, any other file): does every path that narrows a tier apply them? Check computed, --base, --card, --tier0-base, diff_only, watch_paths, a gate key of scope all, and the edited tier, including cards that name a declared input or another language's file."
  - "A tier with no scoper whose counter belongs to another row: can any path still hand it gate.scoper targets or drop it without running it (explicit targets, --all, diff_only, watch_paths, --tier0-base, card key, covers)? Do the Go-with-Python and C#-with-Python cases have a test that would fail if the hole reopened?"
  - "Go extras when any tier is Go: under a non-Go gate.scoper, and with tier0 of another language, do guard step, //lym:only, comment lint, package carry, test counts, failure report module path and test-first handling act on Go tiers only? Which callers still ask the hub row (Config.Language()) where the tier's row or ExtrasView is meant?"
  - "No language named in the code that chooses between languages: check the changed choosing code for a row name or a Go-specific assumption, and whether the test over every row of the language table would cover a newly added row with no edit, or lists rows or expectations by hand."
  - "lacksCode and card seeds per tier: are they judged by each tier's own row, including a plan in another language than gate.scoper, a symbol target of one language, and a row the repository holds no code of beside rows it does?"
  - "Commit departures and docs: does each Loosened-Check reason hold against the replacing assertion, and do docs/languages.md, the study's status text, the gatecli doc.go and the computeScope comment claim only what the code does?"
---

Seed pass: no findings have been judged.
The decision record holds only the Goal; its Scope, Decisions and Constraints sections are empty, so the Goal and the study's tasks 1, 3 and 5 are the answer key.
