---
round: 2
focus:
  - "internal/burlerengine/shellwords.go, splitShellSegments and mayRunShellCode: is a here-document body still read as commands when the shell that runs it is named away from the opening line (an earlier line of a loop or group, a pipe or && continued past the body, a subshell or group piped to a shell later)?"
  - "internal/burlerengine/shellwords.go, the newline case of splitShellSegments: is a git call inside a command substitution in a body with an unquoted delimiter read, including after ; and across lines, while the same body under a quoted delimiter is not?"
  - "internal/burlerengine/shellwords.go, endOfHereDocumentBodies and the delimiter parsing: can a delimiter that differs from the one bash uses, or a << that opens no here-document in bash, leave later commands unread?"
  - "internal/burlerengine/shellwords.go, shellCodeRunners and mayRunShellCode: which commands that run stdin as shell code, including one reached through sudo or env by an unreadable name, still have their bodies skipped?"
  - "internal/burlerengine: do the comments and docs in shellwords.go, cluster.go, doc.go and the change description state the rule for reading here-document bodies as the code applies it?"
---
