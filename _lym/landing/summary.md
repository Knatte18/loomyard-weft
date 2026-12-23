# Check help text length and test counts before a commit

`lym loom lint-limits` reports, with no test run, the two limits that the source alone can break:

- each command help text over its byte cap;
- each Go test package that declares more tests than at the merge base with the parent branch.

Until now a writer that runs no tests learned of either only from a failed verify run, which cost a fixer or a halt.
The darn writer's instructions now name the check beside `lym loom lint-comments`, before each commit.

## Design decisions

- **The cap has one home.**
  `maxLongBytes` in `cmd/lym/clitree_test.go` stays the only declaration, marked `//lym:help-cap`.
  The new package `internal/helplint` finds the constant by that marker in the working tree,
  so a repository without the marker has no cap and hears nothing of one.
  `TestCLIForm_EveryCommand` asserts that the marked cap is the one it enforces.
- **Help texts are read from source.**
  The installed binary holds the old texts, so the lint follows literals, constants, concatenations, `fmt.Sprintf`,
  texts passed through a function's parameter, and functions with one return statement.
  A part known only at run time counts no byte.
  Such a text within the cap is listed under `partly_read`, and the test over the built commands still judges it.
- **The test count is the existing one.**
  `internal/gatecli/testcounts.go` now shares its count and its judgment between a tier run and the new `TestCountRises`.
  A rise stated with `lym gate baseline raise` passes both.
- **No `--base` flag.** The verb always counts from the merge base with the parent branch, as a tier run does.
- **A count that cannot be read is an error** in the verb, where a tier run only logs it.

## Tests

`TestLintReportsEachHelpTextOverTheDeclaredCap` in `internal/helplint/lint_test.go` is a new top-level test:
the package is new, so no existing test covered reading help texts from source.
The other cases extend existing tests, including an assertion that the check without a run agrees with a run's findings.

The help text lint was run once over this repository: it took 0.3 seconds, found no text over the cap
and listed nine texts as partly read.
The verb itself was not run on a live hub from this branch; run `lym loom lint-limits` once after an install.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
