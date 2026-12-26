---
round: 1
focus:
  - "Tier of another language runs whole: trace every call form and narrowing path (computed, --base, --card, marked, all, tier0 base, diff_only, own and batch keys, covers, edited tiers, tag and vet tiers, guard step, inert-only diffs, explicit targets). Does any path still hand such a tier the hub's targets, skips, held tests or a narrowed or empty share, or leave out a tier that should run? Include a hub whose tier0 is not of the hub's language, and a hub with no tier of its own language."
  - "Every read of the hub's row or the hub's build: sweep callers of Config.Language(), scopeKindOf, Config.Scoper and Config.Build, in changed and unchanged files. Which of them concern a single tier or a single file and so should read that tier's row or build? Weigh each against what the study leaves to later tasks."
  - "Any combination of languages: does the code that chooses between languages name one, directly or through a Go-specific predicate or default? Check with gate.scoper naming each row (none included), three or more languages, and rows whose scope kind behaves differently (card as diff, own as diff, narrows the all form, one target per invocation)."
  - "The every-row test: does it prove the operator's claim with no edit for a new row? Check which parts of the path it drives through real code and which it supplies by hand (config load and checks, tier lines, covers, scope computation)."
  - "One build per distinct command and directory: check build identity (unset versus anchor dir, cleaned paths, env and timeout_min) in the call, the farm key, the green fingerprint, closing lines and failure report, red-first checkout and unused-imports. Can a tier be blocked by, or counted as built by, another tier's build, or a needed build be skipped?"
  - "Red-first and unused imports with several languages: which tiers and builds are selected, what happens when a language has no tier or no build step, when one of several builds fails, and which message and way forward the user gets."
  - "Config and writer-facing text: tier scoper and build decoding, defaults, refusals and key names; covers across languages; the tier lines when gate.scoper is unset or none. Do the template, docs, package docs, command help and pattern/PATTERN-language-table.md agree with what the code does, including the study's status note?"
---

This is the seed pass, so no finding has been judged.
The entries follow the decision record's requirements and the areas the diff changes.
The study `docs/research/hub-several-languages.md` leaves per-language scope derivation and several other places to later tasks, so a gap there is judged against that list.
