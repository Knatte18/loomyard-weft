```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F14 and F15 fixes.

Findings left unchecked: none.

1. **LOW** — card 9 (`09-tenter-shim-grant.md`, "The directory", inside-a-tent bullet), a sibling the F14 fix did not reach.
   - **Issue:** this site also computes the shim root from the caller's environment. It fills `GitShimDir(tenterPath)` if that exists, and otherwise `GitShimRoot()`, "which the session's own start made".
   - **Why it is false:** F14's premise is that a program in a tent may move `HOME` or `XDG_STATE_HOME`, which the changed card 1 now states. A code run started under a moved value computes a root the session's start never made. Neither path exists, so the `{kind: dir}` placeholder has no directory to name and that code run fails to start.
   - **Evidence:** card 9's own text ("`{kind: dir}` requires"), and `internal/standalonestate/standalonestate.go`, where `stateHomeFromEnv` and `stateHomeFor` take the base from the environment. I did not check whether the policy's other state-derived placeholders already fail the same way under a moved state home.

The rest of both sets is covered:
- **F14:** all four `gitexec` spawn sites go through `RealGit`, and the raw-spawn search found no other non-test `git` spawn outside test kits. Both recognisers, `RealGit` and `StripGitShimDirs` (used by card 10), go through `IsGitShimDir`. No plan card still names `UnderGitShimRoot`.
- **F15:** of the shim's reads, only `Repo` needs the no-work-tree handling. `Alias` is a `config` read, `IsCommit` answers a bool, and `hooksDir` and the reset's `rev-parse` run only after a call has routed to the worktree.

Tool calls:
- One grep of the plan for shim-directory references, plus raw `git` spawns in the code: my context did not hold cards 3–6 or the spawn set.
- One grep of cards 7 and 8 for lookup sites: used to rerun F15's set over the changed text in one pass.
