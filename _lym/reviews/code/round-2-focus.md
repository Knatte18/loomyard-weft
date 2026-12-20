---
round: 2
focus:
  - "internal/shellguard/readonly.go (the lymReadOnlyAllowed map) with internal/shellguard/rows_integration_test.go: which lym quarry subcommands can a read-only session run, can any of them write a worktree file, and do the tests pin both the allowed and the refused side?"
  - "internal/quarrycli/move.go, moveLines: when source and destination name one file through different spellings (symlink, hard link, case), or a write fails partway, can the moved block or other file content be lost?"
  - "internal/quarrycli/move.go, moveSourceOf: what does the verb do for a glyph that resolves to no single standalone declaration (a self glyph, a member of a grouped const, var or type block, one name of a multi-name declaration), and do the move help and tests agree with that behaviour?"
  - "internal/quarrycli/move.go, moveDestinationOf and the directory creation in moveLines: does every refused move, including a malformed destination line, leave the tree unchanged?"
  - "internal/linemove/linemove.go (cut and withBreak) against internal/linemove/doc.go: do the blank-line rules and line-ending preservation hold for runs of blank lines, edges of the text and CRLF text with a missing last break?"
---
