---
round: 1
focus:
  - "internal/planglyph (alphabet.go, handle.go, resign.go, plangate.go, create.go): does any choice by glyph language still treat one alphabet, or an unknown or empty one, as Go, and what does each lookup do when no entry exists?"
  - "internal/planglyph Python naming: is the owner passed to quarry correct for nested class chains, module-level functions and decorated or async heads, across Create, rename and re-sign?"
  - "internal/planglyph Go and C# behaviour: does moving the branches into alphabet.go preserve naming, interface-method detection, re-sign minting and finding wording for both?"
  - "File-only plans (no glyph alphabet) in planglyph and planparser: does every path stick to file-level checks, and what do the added csharpseed.go and pythonseed.go lines change for mixed-language or non-source paths?"
  - "alphabet_test.go and glyphchain_fileonly_test.go: would a language-table alphabet without behaviour fail the test, and does the file-only chain test exercise the paths it claims?"
  - "docs/languages.md, pattern/PATTERN-language-table.md and _lym/landing/summary.md: does the diff bear out each claim, and is each change licensed by the board entry?"
---

Seeded from the board entry and the diff's file list and commit messages.
