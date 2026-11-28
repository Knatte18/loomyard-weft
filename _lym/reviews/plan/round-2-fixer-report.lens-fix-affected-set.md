```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search and check the fix covers every member.

Findings I left unchecked: F17 and F18. Neither premise is a set of sites. F17 is one sentinel mapping and F18 is one ordering in `Call`.

**F16** (every pre-shed read that fails on a detached task HEAD): covered.
- Both callers of `landingBranches` (`internal/loomcli/sharedbootstrap.go:414` and the `DescribeTable` closure at `internal/loomcli/wiring.go:1050`) get the fix through the one function, and card 8's ImpactSummary says "for both its callers".
- None of the other `CurrentBranch` reads in loomcli touch the task code checkout:
  - `landingdeps.go:951` and `landingdeps.go:1064` read the parent's or prime's worktree.
  - `landingdeps.go:1070` reads the records worktree.
  - `landingdeps.go:1008` reads the records worktree (`repo := gitrepo.New(fabricengine.RecordsWorktree(l))`), which is never detached.

**F19** (marker readers that hold a code worktree path): covered.
- Callers of `readLocalBranch`:
  - `pusherreads.go:124` and `pusherreads.go:205` pass the records path, and the card now says records paths read no marker.
  - `pusherreads.go:155` and `pusherreads.go:217` pass `l.WorktreePath()`.
  - `pushanchored.go:132` passes either side.
- Callers of `pushClassified` (`bolt.go:147`, `landing.go:51` on the prime, `coalesce.go:77`, `pushanchored.go:331`) fall under the "code worktree path / records or Bolt path" split.
- `RefusedPushStands` and `parentHoldsTaskWorkAt` take a `Location`, so `DetachMarkerPath(l)` under `AnchorPath()` reaches them directly.

**F20** (in-package tests that would close an import cycle once `fabriccli` imports `runpusher`): covered.
- `internal/runpusher/newdeps_integration_test.go` is the only internal test in `runpusher` or `fabriccli` that imports `hubforge`, `loomcli` or `fabriccli`. The card moves its one `hubforge`-using test out.
- The other test in that file, `TestNewDeps_WaitWakesOnAPushNowMark`, uses no `hubforge`.
- The only non-test packages that import `fabriccli` are `configcli`, `hardencli` and `hubforge`, and no internal `runpusher` test imports any of them.

no findings

Tool calls made:
1. grep of `CurrentBranch()` in loomcli plus `wiring.go:1040-1056`: my context lacked the full set of branch reads on the arm path (F16).
2. grep of the `readLocalBranch` and `pushClassified` callers: my context held only their definitions (F19).
3. A loop over the internal test files of `fabriccli` and `runpusher` looking for cycle-making imports, plus a list of the packages that import `fabriccli`: my context held only one runpusher file's imports (F20).
4. `landingdeps.go:996-1012` and its function list: needed to tell whether the read at line 1008 hits the task code checkout (F16).
