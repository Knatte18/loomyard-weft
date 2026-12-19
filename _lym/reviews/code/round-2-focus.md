---
round: 2
focus:
  - "internal/shellguard/foreignscript.go, internal/langtable/langtable.go, internal/langtable/languages.yaml, docs/languages.md: where do the script interpreters of languages with no row (perl, ruby, php) come from, can a later row claim one for its own hub without a shellguard edit, and what does Parse do with a script interpreter two rows name?"
  - "internal/shellguard/rows.go (Rows and its load-time check) and its callers in internal/shuttleengine/claudeengine (settings.go, manifest.go) and internal/shuttleengine/codexengine (guards.go, manifest.go): which language table does each path read, and is it handed in at the call, as PATTERN-language-table asks of a site that reads every row?"
  - "The python refusal text in internal/shellguard/rows.go, the deny_python comment in internal/shuttleengine/template.yaml, the python guardrail clause in docs/overview.md and the foreign-script row: with deny_python true and with it false, is what a run session of a Go hub and of a Python hub is told what actually happens to a python3 call?"
  - "internal/shellguard/foreignscript.go: for a hub on the none scoper or a language with no row, which interpreters are refused, and does the refusal text claim only what lym knows about that repository?"
  - "internal/gateslot/launchguards.go (LoadLaunchGuards): for a gate config the full load rejects, including a gate.scoper that is not a string, does a session launch or get refused, and does that match the function's doc comment and tests?"
  - "Tests of installed shell guard rows in internal/shuttleengine/codexengine and internal/shuttleengine/claudeengine: does any fail if an interactive session starts getting the foreign-script row, or an autonomous one stops getting it?"
  - "_lym/landing/summary.md and docs/overview.md (both engines' guard row paragraphs): do the Merge danger line, the Design decisions and the listed row install conditions match the diff?"
---

The questions cover the areas where the round 1 fixes are expected to add new text.
