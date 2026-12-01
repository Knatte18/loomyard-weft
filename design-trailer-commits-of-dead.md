# fabriccore.TrailerCommitsOf is reached by no main package

`trailer-commits-of-dead` · Note · bug, fabric

## Seen (2026-12-01, upkeep checks)

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) fails on main:
`internal/fabriccore.TrailerCommitsOf` (`internal/fabriccore/trailer.go`) is reached by no `main` package.
Only `internal/fabriccore/trailer_test.go` calls it.

`7a38ba6ea` (`fabric-core-records-guards`) added it.
`fabricengine.TrailerCommits` instead reads the carrying commits through git, as `73d4e0898` (`record-history-check-cpu`) made it, and filters them itself.
That the two landings together left the function without a caller is an inference from the two commits.

## Idea

Remove `TrailerCommitsOf` with the test rows that check only it, and `LoggedCommit` if nothing else uses it.
Or give it its first caller, by having `fabricengine.TrailerCommits` use a core rule for its filter loop.
