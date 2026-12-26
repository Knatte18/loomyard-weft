---
round: 1
focus:
  - "Preset added beside other languages (internal/configcli/presetadd.go, preset.go): go through every setting of every row's preset, scalar ones outside the gate module included (such as shuttle.deny_python), and settle whether each leaves the other languages' settings as they were, across several presets added in turn and run again."
  - "Any combination of languages, the operator's rule in the record: settle whether rows with no preset or no source extension, a hub whose gate.scoper names such a row, and hubs whose tiers were set by hand all behave under both `lym config preset` and red-first; check languagesBeside, ownsHub, tierNumbersFor and gateKeysWith for assumptions that hold only for today's rows."
  - "Prove it with a test over every row: settle whether checkPresetsBeside, checkRedFirstBeside and changedTestOf cover a newly added row with no edit and assert what the change claims, for rows without a preset and for adding a preset after another added language too."
  - "Which changed files count as a language's tests (redFirstLanguage.mayHoldChangedTest, redFirstLanguages in internal/gatecli/redfirstlanguage.go): settle cases where a language is left out or pulled in wrongly, such as deleted files, non-source test data, files two rows claim, inert paths, a tier whose counter is another language's, and the single-language hub behaving as before."
  - "Joining verdicts across languages (joinRedFirstReports, runLanguagesRedFirst): settle whether the exit precedence, the handling of a signal exit, the message and envelope of a mixed result, and the text of docs/languages.md and the verb's help agree with one another and with what the gate's consumers of the exit code do."
  - "Running one language's red-first through ViewOf: settle whether everything a kind reads is that language's in the view (shared build, build dir and packages, Go module lookup, tier fit), since ViewOf says it serves scoping alone and a tier with no build of its own reads the hub's."
  - "No language named in code that chooses between them: check the new and changed code, the refusal and way-forward texts included."
  - "Docs and contracts: check each statement in docs/languages.md's new setup section, the per-hub docs, docs/overview.md, the darn recipe and fragment and pattern/PATTERN-language-table.md against what the code does."
---

Seeded from the decision record's goal and operator decision, and from a read of the core diff. No verdict is implied by any entry.
