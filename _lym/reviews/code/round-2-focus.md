---
round: 2
focus:
  - "internal/rewriteengine (grammar.go#visit and check.go, the CommentsOnly and checkSourceFiles path): when a removed comment lets a formatter join lines and drop a trailing comma, does check keep the formatted layout, and does it still report a real code change in Rust, TypeScript and Python (one-element tuples, subscripts like x[a,], TypeScript elisions, Rust macro token trees)?"
  - "internal/sourceformat/rustfmt.go and formatterOf in internal/rewritecli/cli.go: can lym rewrite check change any file other than the ones it was given, such as a Rust module declared by a given file, while other workers hold uncommitted edits? Are edition, rustfmt.toml lookup, file mode and failure notes still right?"
  - "contracts/specs/rewrite-coordinator-spec.md, the report and details files of leads and checkers: every plan numbers its areas from 01 and lym shuttle run refuses an existing output file. Can a pilot, a round or a second checker overwrite or collide with an earlier file, and does the last section read every details file?"
  - "contracts/specs/rewrite-coordinator-spec.md, section A checker: can an area be answered commit while a block still fails, in particular a file whose code changed and which check therefore does not format? Also check that the pilot, section 3 and the post-gate subagent say consistently who formats and who commits."
---

The entries cover the areas where round 1 found weaknesses.
