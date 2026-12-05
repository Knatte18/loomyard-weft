---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: The comment's first line is split into two sentences, not the one reworded line the fix proposed, since that line ran past the comment line-length limit and its comma break was refused by the comment lint.
---

## Changes

- F1 (`19ffb1cde`): in the OldLayout row of `internal/fabriccli/reconcile_missingbolt_integration_test.go`, each rewritten commit is now built in origin (`h.RecordsBare`) on the pushed parent and tagged there with `update-ref`, so the store lacks it and the reset's fetch runs.
  The row also asserts that `refs/heads` and `refs/remotes` in the store read the same before and after the reset.
  Red-check: with the fetch disabled in `tagsOriginLacksByTree` (`internal/fabricengine/clone.go`), `TestCommand_HubWithoutItsBoltNamesTheResetClone/OldLayout` ran and failed, the refusal reading 2 commits where the row expects 1.
  Red-check of `--refmap=`: with it dropped, the row still passed, so the refs assertion does not fail on that break; git's opportunistic update only touches refs the configured branch refspec matches, and the fetch names tag refs.
  The assertion stays as the review asked, as a guard against a fetch that writes branch or remote-tracking refs.
- F2 (`6f77a7bbb`, `5947aca40`): `flatProfile` in `internal/runprofile/reinterpret.go` returns `(flat, mixed bool)`.
  A profile with a mapping at module depth beside a value that is none is mixed: `ReinterpretFlatProfiles` flags it with the editor way forward and leaves it as it is, so its valid recipe blocks are kept.
  A new row in `TestReinterpretFlatProfiles` holds the review's example.
  Red-check: with mixed detection broken, that row failed, the profile being replaced with the template's `light` profile in place of the one flagged line.
  The second commit updates the test's and `flatProfile`'s doc comments, which the consistency fork found stale.
- F3 (`649bafa60`): the comment above `RefuseHubWithoutBolt` in `internal/fabriccli/fabric.go` now names the old layout beside the killed clone.

Gates run after the changes: `lym gate test ./internal/runprofile --tier 0` passed 46 of 46, and `lym gate test ./internal/fabriccli --tier 1` passed 299 of 299.
`lym loom lint-comments` reports ok.

## Self-check

All four forks returned a report; each is saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness: no findings.
- fix-consistency, LOW: the `TestReinterpretFlatProfiles` doc comment misdescribes the new row. Fixed, in `5947aca40`.
- fix-consistency, LOW: the `flatProfile` doc opening describes one result of two. Fixed, in `5947aca40`.
- fix-proposal, LOW: the refs assertion probably does not fail when `--refmap=` is dropped. Fixed as far as it holds: I ran that break and the row still passed, so it is recorded above, and the assertion is kept as the review asked, for a fetch that adds a branch refspec.
- fix-proposal, LOW: a flat profile with a mapping inside a module is now mixed and kept, where it was replaced. Disputed, premise false: the old flat shape held scalar keys only under a module, per the rows of the commit that introduced the profiles (`70b2510a7`, `loom: {plan_max_bounces: 1}`, `darn: {review_max_bounces: 2}`) and `loom: 3` refused as a non-mapping module.
- fix-affected-set: no findings.

## Disputed

- fix-proposal's second finding (self-check, not a review finding): ground `premise false`.
  Evidence: `git show 70b2510a7 -- internal/runprofile` shows the old flat template and its test rows with scalar keys under each module, and `internal/runprofile/reinterpret_test.go:232` holds the same shape.

## Deferred

None.

## Rulings

None.
