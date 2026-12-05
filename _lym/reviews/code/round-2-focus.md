---
round: 2
focus:
  - "internal/pythonimpact/narrow.go newModuleIndex and deriveChanges: an absolute import whose dotted name starts at or above the tier dir (tier dir `app`, test importing `app.flat.calc`) must select the importing test; settle whether suffix keys cover worktree-relative paths while the indexed values and Scope.Files stay tier-dir-relative."
  - "internal/pythonimpact/lex.go tokenize: a leading UTF-8 BOM must not join the first word, and a lone CR must end a logical line as LF does while CRLF stays one line end; settle whether imports on the first line and after lone CRs are read."
  - "internal/pythonimpact/lex.go readPytestPlugins: a string-valued pytest_plugins such as \"a.b, c.d\" must yield one module per comma-separated item; settle whether each non-empty trimmed item becomes its own import."
  - "internal/gatecli/farm.go listener: under the python scoper farmLanguage returns empty; settle whether CallerToolchain and its warning are skipped, with one log line that the scoper names no farm language."
  - "internal/gatecli/scope.go and tiers.go comments about noTests, moduleTargets and dotnetScope: settle whether they now cover every scoper that selects tests, python included."
  - "_lym/landing/summary.md Merge danger section: settle whether the Blast radius word covers the shell-guard `.py` deny and the build-cache trim the diff also changes."
---

Round 1 found a design gap in suffix matching; this round verifies its fix and the smaller corrections.
