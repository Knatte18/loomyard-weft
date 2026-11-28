```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked each sentence the fix added or rewrote that states a fact about the code against HEAD.

- **LOW**, card 7, Join paragraph: "so a landed run's work is never merged into the task branch again".
  This is an overclaim. The bound holds only while the entry's `TaskHead` equals the task head. Once the task branch has moved past that head, `Join` clears `landed` (card 7 line 85). The lock-free merge then brings the parent's squash of the earlier landing into the task branch. Card 7 intends that case, in the row "a run whose task branch gained a commit after it was marked `landed` lands that commit". The sentence should be scoped to "while its task head is unchanged".

Every other claim I checked holds:
- `preconditionUnmet` comes before the tackler catch-all in `decideDrive` (`internal/sheddriver/driverules.go:277-278`, catch-all at about line 298).
- `shedworktree.Snapshot` calls `CurrentBranch` (`internal/shedworktree/shedworktree.go:74`).
- `PairTaskBranch` falls through to the records worktree when `worktreeBranchAt` sees a detached HEAD (`internal/fabricengine/pairbranch.go:84-110,127-128`).
- `ReasonPreconditionUnmet` exists (`internal/shedengine/run.go:39`).
- The `.lym` exclude is anchored at `excludePatternFor(l.AnchorRel, j.Name)` (`internal/fabricengine/junction.go:669`).
- `TestNewDeps_WaitWakesOnAPushNowMark` uses `pairTargetIn` from `internal/runpusher/seams_test.go:24`, so once the moved test leaves, `newdeps_integration_test.go` can drop `hubforge`.
- `runpusher` does not depend on `fabriccli` (`go list -deps`), so the new production import adds no cycle.
- `hubforge` imports `fabriccli` (`internal/hubforge/hub.go`).

Tool calls:
1. `driverules.go:272-300`, `pairTargetIn`'s location, loomcli's `landingBranches` callers and junction exclude lines: to check rule order, whether the moved test leaves `hubforge` unused, and the second caller. My context held only lines 260-272 and 320-345 of `driverules.go`.
2. junction `DotLymDirName`/`excludePatternFor` uses and the repo's `.gitignore`: to confirm which `.lym` path is excluded. My context held only lines 645-665.
3. `go list` over `runpusher` and `fabriccli`: to rule out a production import cycle from the new `fabriccli` → `runpusher` import, which my context had not shown.
