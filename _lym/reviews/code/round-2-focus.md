---
round: 2
focus:
  - "internal/shellguard/interpreter.go, fileWriteCallPattern (commit b3f061fd6): which inline or heredoc scripts that write files pass, and which read-only ones are denied? Try open() with nested calls, r+ modes and shell-escaped quotes."
  - "internal/shellguard/interpreter.go, inlineScriptFlagPattern, and internal/shellguard/rows.go, inPlaceEditCommandIn and the shell-edit row's Forms (commit b3f061fd6): are perl -E and ruby in-place switches refused, what new false denies follow, and does every reader of Forms agree with the added form?"
  - "Do the comments in internal/shellguard/rows.go, interpreter.go and doc.go (commits b3f061fd6, c89680a4b) state the limits and false denies the patterns have, including nesting depth, piped heredocs inside a shell -c script and which flag words count as inline script flags?"
  - "Do contracts/stencils/engine/claude/edit-directive.md and contracts/stencils/engine/codex/edit-directive.md (commit 976f43e0d) and docs/overview.md (commit c6a2eb3cd) describe what the guard refuses as the code does?"
---
