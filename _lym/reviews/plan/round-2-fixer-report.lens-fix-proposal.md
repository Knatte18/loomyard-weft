```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal check found nothing: none of the five proposals (F16 to F20) breaks a case I could build or anything elsewhere in the artifact.

- **F16:** a detached checkout with no marker still gets its task branch, because `PairTaskBranch` reads the records worktree's branch in that case. The run then arms and reaches `Shed.Restore`, which turns the missing marker into card 8's blocked halt. The second `landingBranches` caller at `wiring.go:1050` only gains the detached case, so nothing it does today changes.
- **F17:** card 8's restore halt is a blocked status with the `ReasonPreconditionUnmet` prefix. `preconditionUnmet` (`driverules.go:333-338`) and arbiterstop (`arbiterstop.go:178`) already read that prefix, and battenshed's halt (`create.go:159`) uses it, so it hands back to the parent with no tackler. A done status skips the restore, so the done short-circuit in `stepLocked` (`run.go:226`) is kept.
- **F18:** the `landed` read needs `TaskHead` to equal the task head. A task branch that moved on still merges, and `Join` clears its outcome (card 1). The re-read after `parentMergeTip` covers the backstop setting the outcome during the tip read. I found no row in cards 7 or 9 that this skip contradicts.
- **F19:** the anchor's `.lym` is a junction into the records worktree's `.lym`, which the records repository excludes. So a marker under `AnchorPath()/.lym` is ignored on both sides, on a `"."` anchor and on a subpath one.
- **F20:** `fabriccli` now importing `runpusher` adds no new test cycle. `runpusher` is the only package that both sits under `runpusher`'s imports and has package-internal tests importing `hubforge`. After the move, the test left in `newdeps_integration_test.go` uses `pairTargetIn`, which builds its own pair with no `hubforge` (`seams_test.go:24-36`), so the file can drop the import. The moved test uses only exported `runpusher` identifiers (`NewDeps`, `Target`, `Conditions`, `PauseCovers`), so it compiles from `package runpusher_test`.

Tool calls:
- `go list -deps` of `runpusher` and `fabriccli`, plus a scan of package-internal tests that import `hubforge`: my context lacked the import graph needed to test F20 for new cycles.
- `junctionnames.go` and `ls -la .lym`: my context lacked where the anchor's `.lym` junction points, needed for F19.
- `pairTargetIn` in `seams_test.go`, the `hubforge` lines of `newdeps_integration_test.go`, and `git check-ignore` on the records worktree's `.lym/detach-marker`: my context lacked whether the remaining test still needs `hubforge` (F20) and whether the records side ignores the marker (F19).
