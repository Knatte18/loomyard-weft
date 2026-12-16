# Say the verify fixers are spent when Weaver stops on a failing verify

When the plan-level verify still failed after Weaver's last verify fixer, the stop reason opened by saying a fixer
would take the failure, and quoted how many times the session could be re-prompted.
Neither was true of a stopped row, so a reader could take it that the run was still being repaired.

The reason now says that every verify fixer is spent and how many ran,
then gives what failed, and the log of the last verify run when there is one.
A dirty worktree runs no verify, so that reason lists the paths and names no log.

Closes #475

## Design decisions

- The count covers the fixers whose strand was recorded as started, over every call on the run.
  A fixer that started and was later lost counts; one whose strand never started does not.
- The stop reason leaves out the failing tests' output tails and the log tail, and puts the log path last,
  because the bound on a stop's cause keeps only its start and end.
  A long list of failing identities can still be cut in the middle; the log named at the end has the full output.
- `runplan.RenderVerifyGateFailure` is split out of `RenderVerifyGateFindings` and returns what failed,
  without the evaluation number, the re-prompt limit or the fixer's way forward.
  The text a fixer receives is meant to be unchanged.

## To check by hand

- `spentFixersCause` (`internal/weaverengine/verify.go`) appends the log path after the card hint,
  so that the path survives the clip on a stop's cause.
  No test runs that with several failing identities and a long hint.

## Merge danger

**Door:** two-way
**Blast radius:** runplan
