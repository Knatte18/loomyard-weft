---
round: 1
focus:
  - "internal/burlerengine/shellwords.go, the newline case and endOfHereDocumentBodies: does a skipped body hide text the shell does run? Settle it for an unquoted delimiter whose body holds a command substitution ($(...) or backquotes), compared with a quoted or escaped delimiter."
  - "internal/burlerengine/shellwords.go, mayRunShellCode and its 'line that opens it' scope: can a body reach a shell through a command outside that line? Trace a here-document closing a multi-line loop or group (done <<'LIST' with eval or a shell inside the loop), a pipe or && continued after the body, and a subshell or group piped to a shell on a later line."
  - "shellCodeRunners and mayRunShellCode: settle which commands that run their stdin as shell code the list and the matching miss or over-match (for example su, sudo -s, ssh, xargs, parallel, versioned or other shell names), and whether matching any word of the line, not only the command name, agrees with what the doc comments claim."
  - "Delimiter and << detection in splitShellSegments: does the word read as the delimiter, and the place the body ends, match bash? Check <<\\E, quoted or empty delimiters, $'...', <<- with a space before the delimiter, a delimiter line inside $(...) followed by ), comments or line continuations on the opening line, and several here-documents on one line."
  - "The arithmetic counter for (( and )): can a here-document be missed, or a shift be read as one, with nested subshells written (( or ) ), with )) that closes two subshells, or with $[...], let or [[ ]]? Check what an unbalanced count does to later lines."
  - "A wrongly read delimiter or unterminated body skips everything to the end of the command: settle whether any input lets a real git mutation after the here-document go unread."
  - "Other readers of splitShellSegments in internal/burlerengine (directory, variable and throwaway-repository tracking): does dropping body segments, including the persists and compound handling, change their results, and is that tested?"
  - "internal/burlerengine/cluster_test.go: does each new case fail without its own part of the change, and do the cases cover the failing command of the issue and the body-runs exceptions (eval, source, ., unreadable command name)?"
  - "The prose in shellwords.go, cluster.go and doc.go: do the three statements of when a body is read agree with each other and with the code?"
---

Seeded from the diff `32da8fcb7..HEAD` (one commit) and the decision record, which asks that a here-document body be read as data unless it feeds a shell, with the case added to the tests. The change makes the audit read less than before, so round 1 should weigh missed git invocations first.
