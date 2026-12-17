---
round: 1
focus:
  - "internal/driftengine/reinterpret.go, skipFileArgument: is every match really safe to remove? Check the long-option branch against a valueless switch followed by a positional {skip_file}, an option whose value is mandatory to the command, -e/--env after a tool where it does not assign a variable, and an argument inside a longer quoted string or after `--`."
  - "internal/driftengine/reinterpret.go, withoutSkipFileArguments and argumentRemainder: does the resulting command keep its shell meaning for backslash-continued lines (placeholder argument on the last line, flag and value split across lines, first line), for newline-separated commands in a block scalar, and for adjacent operators such as `;`, `&&`, `|` or `)`?"
  - "internal/driftengine/reinterpret.go, DropSkipFileArguments re-encoding the yaml node: are the hub's comments, scalar styles, anchors or merge keys and any multi-document content preserved, and what happens to a step or command expressed through an alias?"
  - "Does the hub walk (internal/hubreconcile/reinterpret.go) deliver what the goal asks: applied once per hub, orch told both rewrites and flags, including a flag-only run with no rewrite? Is a flagged case lost or repeated once the id is recorded?"
  - "The flagged line's way-forward command (`lym config drift --set '<step>={command: ..., timeout_min: N}'` from the prime): is it accepted by the config verb as written, and does it keep the step's other keys such as dir?"
  - "internal/driftengine/reinterpret_test.go and configreg_test.go: do the tests cover the edge forms their doc comments and the function doc claim, and is each new test worth its cost, including the testtiming:keep marker's reason?"
  - "docs/research outcome text, internal/driftengine/doc.go and the commit message (Root-Cause trailer, the claim that the drift migration was deleted): do they match what the code and history actually show?"
---

Seed focus only; nothing has been judged yet.
