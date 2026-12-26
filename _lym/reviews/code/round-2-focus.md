---
round: 2
focus:
  - "internal/planglyph/languagemismatch.go#languageMismatchFindings beside internal/planparser/validate.go#checkLanguageMismatch: do the two halves agree for a plan over two languages that creates, edits or re-signs targets by path, handle or glyph, whichever language the plan names, and does the message name every language of the files it reports?"
  - "internal/planparser/reflanguage.go (selfReadings, sourceFileRow, RefReadings, otherAlphabetsHint) and its consumers, including checkPathMissing and checkHandleMalformed in internal/planparser and selfGlyphsHold in internal/planglyph/scope.go: are a C# namespace self glyph, a Python module self glyph, a slash-free dotted unit ending in a source extension (such as app.rs#load), and an unreadable ref each read in the right language, and does a plan of one language keep its earlier results?"
  - "internal/planglyph/resign.go#nameResigns beside the way a Create handle is named: does the result for a re-sign arrow on a card naming files of two languages depend on the plan's own language?"
  - "internal/shellguard/foreignscript.go#knowsEveryLanguage: which hubs lose or keep the foreign-script guard, counting a tier whose scoper is none or names no row, and do internal/shellguard/rows.go#pythonRefusal, internal/shuttleengine/template.yaml, internal/configcli/configcli.go, contracts/stencils/loom/loom-fragment-run-limits.md and docs/overview.md each state the rule the code follows?"
  - "internal/machinecli/setup.go#hubSetupNeeds: does a test call it and go over every row of the language table?"
---
