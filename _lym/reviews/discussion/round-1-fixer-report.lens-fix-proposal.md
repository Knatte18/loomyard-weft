```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal: I checked each proposal the fixer carried out as written by trying to build the case where it is wrong.

- **BLOCKING.** D2, the record is removed "at a hold" (F4's proposal); D3 resolves the `relaunch` target from the identity record (F1); D4 scopes `relaunch` by "the identity record's starter".
  Taken together, these mean `relaunch` can never be served.
  Reed's `RelaunchStrand` refuses a strand that is not held (`internal/reedengine/hold.go:108-110`).
  The account move relaunches a strand that shuttle's stop has already held through `EndStrandProcess` (`internal/shuttleengine/stop.go:129`, `internal/shuttleengine/accountrelaunch.go:295`).
  A held strand has had its record removed under F4, so the broker has no pane to resolve and no starter to check scope by.
  So `account`, and by the same path `loom-resume` of a parked driver, is refused for every caller.
  So is `replay` after a reconcile or rebirth, which also remove the record.
  The F13 criterion "a `relaunch` of each kind … is served within scope" contradicts this.
  The record, or at least its starter and worktree, has to outlive the pane binding: clear only the pane and pid fields at a hold, reconcile or rebirth.
  Scope would then read from the record and pane placement from its live binding.
- **MEDIUM.** D5, "`Display`, limited to the caller's own worktree session" (F2's proposal) contradicts D4: "for a loom driver start, in the worktree of a run it parents".
  An orch's brokered loom driver start lands in another worktree's session, which the Display limit refuses or misplaces.
  The limit should be the target worktree's session, not the caller's.
- **MEDIUM.** D3: an orch can no longer end or relaunch a task's strand once the task corrupts `reed.json`.
  D3 refuses when "`reed.json`'s `paneId` for that GUID differs from" the identity record's pane.
  A task can rewrite its loom driver's or any sibling strand's `paneId` in its own worktree's `reed.json`, which its tent can write (D2 Rationale).
  Every orch `end` or `relaunch` of those strands is then refused, and no way forward is named.
  Since the act already targets the identity record's pane, a mismatch could be logged and ignored rather than refused.
- **LOW.** D3, "or when another `reed.json` entry shares that pane": this condition never fires if the broker reads state through reed's loader.
  Reed repairs a shared pane binding at the state load (`internal/reedengine/reconcile.go:167-176`, `clearConflictingPaneBindings`, "The repair runs … at the state load").
  The text should say the broker reads the raw file, or drop the clause.
- **LOW.** D7 / `guardedPaths`: the existing refusal's way forward now leads to a second refusal.
  Adding the tmux and reed socket directories to `guardedPaths` reuses that refusal (`internal/shuttleengine/tenter.go:262`), whose way forward is "list each under read_only".
  A read-only mount does not stop a connect (Constraints, `EROFS` bullet), so an operator who follows that step is then refused by D7's connect check.
  The socket directories need their own way forward: narrow the grant.

Throwaway repositories created: none.

Tool calls:
- grep for `RelaunchStrand` and `EndStrandProcess` callers: my context lacked where the account move and stop hold a strand before relaunching it.
