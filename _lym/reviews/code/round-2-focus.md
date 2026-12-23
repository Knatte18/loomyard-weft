---
round: 2
focus:
  - "In internal/helplint (lint.go: helpTexts, longOf, calls, the file pre-filter; eval.go: named, localValues, formatted, formatVerb), take each way a command's Long text can be built or set and settle whether it ends up measured in the findings or listed in partly_read. Include a filler function with no recognised call, an X.Long package constant, an assignment to .Long, a parameter the body reassigns, and a star width or precision in a format string. Treat a gap in the method as one point, not one per missing form."
  - "In the same reading code, settle whether a text within the cap can be reported over it, for example through sibling blocks, nested closures that declare the same name, or two functions of one file that each define a closure of the same name."
  - "Settle whether what the writer is told agrees with what `lym loom lint-limits` reports for a text read only in part: item 6 of contracts/stencils/darn/darn-fragment-docs-and-commits.md (a stencil that ships to every repository), the partly_read sentence in the Long text of internal/loomcli/lintlimits.go, the Unread doc comment and entries in internal/helplint/lint.go, and the help text paragraph of internal/helplint/doc.go."
  - "In goModuleOf (internal/gatecli/gomodule.go), settle which causes carry errNoGoModule (no go.mod, one that cannot be read, one that names no module, a directory outside the worktree, a hub declaring neither tier) and whether each caller and test of that error still gets what it expects, redfirst_integration_test.go included."
---

The entries cover the help text reading, where both gating findings of this round sit, and the two places next to it where a fix changes what a caller or writer is told.
The review was made over `git diff 618d86ed3f317b03c888a3f087222f274555f340..HEAD`.
