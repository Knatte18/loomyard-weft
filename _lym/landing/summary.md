# Add lym loom lint-limits for help text caps and test counts

`lym loom lint-limits` reports, from the source and with no test run, two static limits that a change can break:
a command help text over its byte cap,
and a Go test package that declares more tests than at the merge base with the parent branch.
A writer can then fix either before committing, instead of learning of it from a later test run.
The darn instructions now tell the writer to run it with `lym loom lint-comments` before each commit.

## Design

- **The cap** is read from an integer constant marked `//lym:help-cap`; here that is `maxLongBytes` in `cmd/lym/clitree_test.go`.
  A repository with no marked constant passes that part.
- **The help texts** are read from the working tree by the new `internal/helplint`, so uncommitted edits count.
  It shares the cap with `TestCLIForm_EveryCommand` but not the measurement: the test measures the built commands.
  A text it cannot read whole, and that is within the cap as far as read, is listed under `partly_read` and does not fail the check.
  The darn instructions tell a writer who lengthened such a text to measure the built help,
  or to take out as many bytes as they added.
  One gap stays silent: when a function's parameter fills `Long` and at least one of its calls is recognised,
  only the recognised calls are measured.
  A call through a function value, or a method call from another package, is in neither list.
- **The test count** shares its reading and judgment with `lym gate test`.
  A count that cannot be read is an error in `lint-limits`, where a test run logs a warning and carries on.
  A repository with no Go module or no parent branch passes that part.

The new package adds the test `TestLintReportsEachHelpTextOverTheDeclaredCap`.

## To check by hand

- Help texts dropped without a word, in `helpTexts` and `calls` in `internal/helplint/lint.go`:
  a filler with no recognised call, a package constant named `Long` and an assignment to `.Long` are now read,
  so check whether the unrecognised calls described above are acceptable.
- A reassigned parameter counted as known whole, in `named` in `internal/helplint/eval.go`:
  it now counts as read in part, so confirm that this covers the ways a function sets a parameter again.
- The writer not being told of texts read only in part, in `contracts/stencils/darn/darn-fragment-docs-and-commits.md`:
  the instructions now say what to do with one, so judge whether that is enough for the texts closest to the cap.
- No test covers a `go.mod` that exists but names no module, which `goModuleOf` in `internal/gatecli/gomodule.go`
  must report as an error rather than as a repository with no Go module.

## Merge danger

**Door:** two-way
**Blast radius:** gate
