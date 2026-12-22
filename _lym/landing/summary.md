# Revert the move of landing and fabric decisions into pure functions

Reverts `77ef2fb2f`, "Move landing and fabric decisions into table-tested pure functions", whole.
That change was meant to cut test code, but it added about 6,100 net production lines and 3,600 net test lines.
The work is to be redone from the code as it was before.

The landing, fabric, pair teardown and git code, their tests and their docs go back to their earlier state,
and `internal/landingcore` is removed.
File length caps and fixture-builder caps go back with them.

The only differences from the parent of `77ef2fb2f` are comments on lines too long for the comment lint:

- The `//gitexec:raw` comment in `internal/gitrepo/pull.go` is shorter and keeps its reason.
- The doc comment of `endOwnedBeforeSession` in `internal/pairteardown/teardown.go` is split into two sentences.
- The doc comment of `TestSettleClaim_DraftEntryOfFinalizeLessRun` in `internal/pairteardown/claim_test.go`
  is reworded so that it can break across lines.

`docs/benchmarks/test-package-cost-ranking.md` still names `internal/landingcore`,
as it did before `77ef2fb2f`: it is a dated report.

## To check by hand

- **Reworded doc comments.** The comments at `internal/pairteardown/teardown.go:394`
  and `internal/pairteardown/claim_test.go:21` change their wording, not only their line breaks.
  Check that the meaning is the same.
- **Merge with `main`.** `main` has since gained "Remove the git shim, the strand broker and the host git behind them",
  and a trial merge conflicts with it:
  - `cmd/lym/filelength_test.go` and `internal/fabriccore/doc.go` conflict in content.
  - `main` deletes `hostrun_test.go` in `internal/fabriccore`, `ownbranch_integration_test.go` in `internal/gitrepo`,
    and `hostbolt.go`, `hostgitrequest.go`, `hostrecords.go` and `tentrecords.go` in `internal/fabricengine`,
    all of which this change edits.
    The merge has to delete them.
  - This change deletes `internal/gitrepo/flows_integration_test.go`, which `main` edits.
    The merge has to keep it deleted, since it did not exist before `77ef2fb2f`.
    `main` adds the subtest `AnIndexBuildLeavesTheCheckoutsIndexAlone` there
    and changes how a push subtest takes the round lock.
    Check that the merged tests still cover what `main` relies on from both, moving them where they do not.

  In any other file both sides changed, the merge has to apply the change from `main`
  to the text from before `77ef2fb2f`, and code that `main` removed has to stay removed.
  The merged result has not been built or tested.

## Merge danger

**Door:** two-way
**Blast radius:** hub
