---
round: 1
focus:
  - "internal/pattern/pattern.go and pattern_test.go: does lookup read the anchor first and fall back to the repository root, for both PATTERN.md and pattern/, and does any path lym creates or writes land outside the anchor?"
  - "internal/patternlint/lint.go: do the lint reads and the reported paths follow the anchor-then-root order, and does the fallback behave the same as in internal/pattern?"
  - "Call sites that passed the worktree root (weaverengine, websterengine, loomengine, loomshed, shedadapters, shedrecipe, samplerengine, operatoragent, shuttlecli, shuttleparity): does each now pass the anchor, and is any reader of PATTERN entries still on the root only?"
  - "The sweep in the goal: besides PATTERN.md and pattern/, is every other path lym reads or writes at the worktree root moved to the anchor with a root fallback, and are the paths the diff left at the root justified?"
  - "internal/pairteardown (sandboxclear.go split out of teardown.go): is the move behaviour-preserving, and does it clear paths at the anchor?"
  - "Tests (pattern_test.go, patternbase_integration_test.go, plan_test.go, spec_test.go, template_test.go, verify*_integration_test.go): do they still check what they say, do they cover anchor-first, root-fallback and anchor-wins-over-root, and have any assertions been loosened?"
  - "Docs and PATTERN files (internal/pattern/doc.go, internal/patternlint/doc.go, pattern/PATTERN-lym-files.md): do they match the new behaviour, and do comments follow the repository's comment conventions?"
---

Round 1 seed. The decision record has only the imported issue under Goal. Its other sections are empty, so the issue text is the answer key.
