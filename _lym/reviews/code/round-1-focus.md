---
round: 1
focus:
  - "internal/gaterun/child_unix.go: does `ulimit -S -c 0` still make the shell's children write no core dump on every shell the prelude runs under, and does any other place that builds or matches the old `ulimit -c 0` string remain?"
  - "internal/farmserve/sandbox_linux.go `LimitCoreDumps` and its callers: does the pipe-helper guard (`keepLowerHardLimit`) still hold when the hard limit is no longer 0, as the board entry asks to check, and does the diff or a comment leave that unsettled?"
  - "internal/gatecli/tierrun_spawn_test.go: does the hard-limit expectation (`Max/512`, `unlimited`) match what `ulimit -H -c` prints for every Max value, and does the test still check what its name and doc comment state?"
  - "Test economy on the added core-limit assertion: does it duplicate the existing command-line check in the same test, or guard the critical behaviour the commit's Root-Cause trailer names?"
  - "internal/gatecli/doc.go and internal/gaterun/doc.go: do the changed paragraphs match the prelude's behaviour, and does the comment on `coreDumpsOffPrelude` claim anything the code does not do?"
---

Small diff: one prelude constant, two docs, one test. Scope is set by the board entry under `## Goal`.
