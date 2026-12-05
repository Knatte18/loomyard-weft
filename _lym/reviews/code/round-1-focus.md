---
round: 1
focus:
  - "internal/heddleengine/glossary-core.md against the entry's Idea: does it hold the named everyday terms (board, entry, task, note, project, run, recipe, decision record, Sketch, autonomy), each as one defining clause with its banned words, and keep the rule to name a ruled-out word and to add a settled term?"
  - "Core lines against glossary.md: does each core definition and each Never list agree with the full line, with no ban or meaning the full glossary contradicts or lacks?"
  - "internal/heddlecli/cli.go resolvePersistentPreRun and verbs.go glossaryCmd: does the glossary verb really run with no hub from any directory, and is the exception keyed so a later verb of the same name cannot slip through it?"
  - "Docs the change touches (heddlecli and heddleengine doc.go, PATTERN-heddle-instructions.md, the discussion stencil comment): does each match the code, and is any other doc or spec still describing lym-glossary as the full glossary, or heddle's verb list without glossary?"
  - "Consumers of the glossary text: do the Discussion prompt and every other reader of Glossary() or glossaryText still get the full glossary, and does only the lym-glossary shipped entry carry the core?"
  - "Tests: does TestCoreGlossaryTermsAreInTheFullGlossary and the glossary assertion in cli_integration_test.go follow the repository's test economy, and does either duplicate a test that already covers it?"
---

Seed focus from reading the decision record and the review-range diff.
