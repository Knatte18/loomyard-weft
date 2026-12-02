```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I ran each changed branch step by step and found no wrong result. Every caller of a changed signature still holds.

- **`RemoveOrphanPair`:** a recorded slug goes to `removeReviewPair` with force. A record read failure returns before anything is touched. An unrecorded slug takes the old archive path unchanged.
- **`RemoveReviewPair`:** an unrecorded slug returns the "no review pair" error with nothing touched, and a recorded one reaches `removeReviewPair`.
- **`removeReviewPair`:** `td.Run` ends the session, then `RemovePair` goes through `removeThrough`, which takes `RemoveLocal` because `Local: true`. With `LeaveClaim` set, the board claim is not settled.
- **`lym pr remove`:** `pullRequestNumber` and `primeOfCwd` keep the old behaviour of `review`. The `Removal.SnapshotTag` and `Removal.SetAsideTag` fields exist, and the package compiled.
- **Refusal text:** the `%d` verb and `req.Number` argument now match in the "already stands" refusal. The test row that matches "already stands" covers it.
- **Tests:** the fixer's red-checks showed `TestRemoveReviewPair` and `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` fail with `Local` flipped to false, and the orphan-routing row fail with routing disabled. The `Local` break made the `prreview` test report `feature/colleague-weft` landing on origin.
- **Architecture guards:** the new `pairteardown` → `prreview` import trips no guard I could find. `cmd/lym/ghguard_test.go` bans `gh` shell-outs, and `pairteardown` is already exempt there.

Two things I could not run or verify. Neither is a finding.

- **`beamcli` test:** `internal/beamcli/dobbyleftover_integration_test.go` drives `tearDownLeftover` but has no "Orphan" reference, so I read it as unaffected. The fixer's tier-1 gate did not include `beamcli`.
- **`--force` snapshot:** with `Snapshot: true`, a dirty review pair without `--force` gets its snapshot tag taken before the removal refuses. A later `--force` run then makes a second tag. This is cosmetic and was not exercised.

Calls made:
1. `grep -rln "pairteardown"` over the test files, plus a grep for layering-rule tests, to find an import-graph guard that the new `pairteardown` → `prreview` import could trip. My context did not hold the other test files.
2. `grep` in `cmd/lym/ghguard_test.go`, `cmd/lym/testonlycode_linux_test.go` and `internal/beamcli/dobbyleftover_integration_test.go`, to read how those guards treat `pairteardown` and `prreview`. Those files were outside my context.

I created no throwaway repositories.
