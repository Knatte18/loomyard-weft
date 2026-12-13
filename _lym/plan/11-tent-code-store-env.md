# Card 11 — tent-code-store-env

**Create:**
- `plan:internal/tenting#CodeStoreEnv` -> `const CodeStoreEnv = "LYM_CODE_STORE"`
- `plan:internal/tenting#WorktreeEnv` -> `const WorktreeEnv = "LYM_WORKTREE"`
- `plan:internal/tenting#InCodeStore` -> `func InCodeStore(dir string) bool`
- `plan:internal/tenting_test#TestInCodeStore` -> `func TestInCodeStore(t *testing.T)`

**Edit:**
- `internal/shuttleengine#tentConfinement`
- `internal/shuttleengine#TestTentAccount`
- `internal/shuttleengine#TestRunner_StartsSessionsInTenter`
- `internal/shuttleengine#TestLaunchInTenter`
- `internal/shuttleengine#TestRevivalLine`
- `internal/shuttleengine#TestCodeRunConfinement`

**Uses:**
- `internal/tenting#InsideEnv`
- `internal/tenting#Confinement`
- `internal/shuttleengine/doc.go`

**After:**
- `5-tenting-host-git-policy`

**Intent:**
D3's two variables, which D10's in-tent verbs key on, so a tented verb tells the hub's code store from a sandbox hub's.
`CodeStoreEnv` names the code store the session's worktree belongs to (its git common dir), and `WorktreeEnv` the worktree root; both sit beside `InsideEnv` in `internal/tenting/hostgit.go`.
`tentConfinement` sets both in the confinement's `Env` at every tented start and revival, and every code run, since all three build their confinement through it:
`WorktreeEnv` to worktreeRoot, and `CodeStoreEnv` to `dotgit.Read(worktreeRoot)`'s common dir, cleaned; a worktree whose git data does not resolve gets no `CodeStoreEnv`, so no verb there takes the in-tent code-store branch.
The agent policy's `env.keep` holds `LYM_*`, so both reach the session.
`InCodeStore(dir)` reports whether this process runs inside a tent (`Inside()`) and the git common dir `dotgit.Read(dir)` finds for dir is `CodeStoreEnv`'s value, both cleaned;
an unset variable or an unreadable git dir answers false, so a hardener's sandbox hubs under `.lym/harden-sandbox` keep running in-process.

Every rendered tented line gains the two variables, so the exact lines `TestRunner_StartsSessionsInTenter`, `TestLaunchInTenter`, `TestRevivalLine` and `TestCodeRunConfinement` expect (`internal/shuttleengine/tenter_test.go`, the `wrappedCmd`, `gitCheckLine` and `hubLine` builders among them) gain `'LYM_WORKTREE=<worktree>'`, and `'LYM_CODE_STORE=<common dir>'` where the fixture's worktree has git data, in `env`'s name order.
`TestTentAccount` asserts, for its session, revival and code-run starts, that the rendered line sets `LYM_WORKTREE` to the worktree and, over a worktree with git data, `LYM_CODE_STORE` to its common dir.
`TestInCodeStore`, tier0, in `tenting_test`, sets the variables with `t.Setenv`, so it does not run in parallel: rows for outside a tent, a linked worktree of the named store, a sandbox repository of another store, and an unset store.
Both layouts are written by hand with no git process, the worktree's `.git` file and its admin dir's `commondir` and `HEAD`, and the sandbox repository's `.git` directory, since a `tier0` test starts no git.
They add about 0.2 seconds to a tier0 run.

**ImpactSummary:** Every tented start's environment gains two variables; nothing reads them until cards 12 and 14.

**Commit:** 11: Hand each tented session its code store and worktree
