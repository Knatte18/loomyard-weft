# llmkit's self-test records Claude's skip instead of skipping a subtest

Every full tier2 run on the farm fell back to the local machine after about 2.5 minutes on the farm.
The farm's missing-program check treats a passing run as unproven when a test skipped with a reason saying a program is not on PATH.
`TestClaude` in `internal/testkit/llmkit` produced such a skip on purpose:
its `neither skips` case ran `llmkit.Claude` in an inner subtest with `PATH` set to an empty directory,
and that subtest skipped with `LLMKIT_TEST_CLAUDE is unset and claude is not on PATH`.
The check read that skip as `claude` missing from the farm and sent the tier back.

## What changed

- `llmkit.Claude` takes a `testing.TB` instead of a `*testing.T`.
  Every caller passes a `*testing.T`, so none changes.
- `TestClaude` hands `Claude` a stand-in `testing.TB` that records the skip reason and ends `Claude`'s goroutine, as a real skip ends its test.
  The test asserts the exact reason, and no skip event leaves the test.

## Design decisions

- The fix is in the self-test, not in the missing-program check.
  The check could have ignored a skip in a subtest whose parent passed,
  but a parent passes whenever its subtests skip,
  so that would also hide a real missing program, such as `claude` or `tmux`, in any table-driven test.
  The check stays as it is, and a real skip from `llmkit.Claude` still reads as a missing program.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
