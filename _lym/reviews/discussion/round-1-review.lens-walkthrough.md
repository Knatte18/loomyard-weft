```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each Decision's mechanism end to end on one concrete case.

**Decision walkthroughs**

| Decision | Case | Result |
|---|---|---|
| D1, per-verb git process figure | a broad remove test with its remote teardown child, counted from trace2 | **Purpose missed.** Nothing assigns a process to a verb call, and the detached child runs after the call returns. |
| D1, pull fast-forward cap of 10 | both sides, no owed tips | Held. `primeAheadByOwedTips` returns early when the ledger is empty, and `HasUnpushed` and `HasUnpulled` fold into the ahead/behind count. The record lists the reanchor commit under the code side, but it commits on the records side (`pull.go:665`). The total stays 10. |
| D2, read once per phase plus `Reread` | pull: records fetch, upstream and sides, then warp fetch, owed tips and fast-forward | Held. `fabriccore.PullFacts.Behind`/`Ahead` are only ever read by `len(...)` (`fabriccore/pull.go:293-303,441-445`), so one left-right count per pair can replace the `CommitsNotIn` lists. |
| D2/D7, lock interleaving test | the D2 criterion's case: another process writes between the pre-lock and under-lock phases | **Purpose missed.** Exported verbs run concurrently give no ordering, so the test is nondeterministic. |
| D3, one runner per kind plus tokens | Add creates a worktree, then rolls it back with the inverse remove | **Broken.** The step that should hand over the token has no carrier (finding 2). |
| D4, git only through gitrepo/dotgit | `InstallPostCheckoutHook` resolving the hooks dir | **Broken.** The in-process read misses a `core.hooksPath` set outside the repository's local config (finding 4). |
| D4, `gitrepo.New` only in the reader | pull's owed-tips read | Held, with a note. It opens a third checkout, the prime worktree (`pull.go:883`), not one of the two sides. The reader has to serve it too. |
| D5 | seed-push outcome from error class, lease and tip | Held. These are read facts the core can take. |
| D6 | comment count | Held. 7,714 lines measured. |
| D7, before/after | the add test on the before commit | Held. It asserts only exported errors and `fabriclayout` kinds. |
| D8, D9, D10 | push rejection; exported API; PATTERN lines | Held. |

**Findings**

1. **MEDIUM, design — `decision-record.md` D1 table, "Git processes per verb" row; D2's fetch-count criterion.**
   The per-verb-call count has no way to assign a trace2 process to a verb call.
   - The fixture marker (`gitkit.FixtureGitEnv`, `internal/gitkit/gitkit.go:22`) only separates fixture processes from all others.
   - A broad test makes several verb calls, and trace2 carries no call id.
   - Detached children (`remoteteardown.go:489-574`, `spawn.go:43-55`) are separate lym processes. Their git processes show as top level and run after the verb returns.
   - So the "no verb call above its before figure" target, and the report's per-side fetch counts, cannot be measured as written. Whether a child's processes count is not stated.
   - Fix: state the attribution method, for example a per-call `GIT_TRACE2_EVENT` directory in a non-parallel test, and whether detached-child processes count.

2. **MEDIUM, consistency — `decision-record.md` D3, bullets 1 and 5.**
   Bullet 1 has each action carry its ownership tokens. Bullet 5 says the token "stays in the run's mutation record". Neither carrier exists today:
   - `fabriccore.Action` has no token field (`internal/fabriccore/action.go:96-119`), and the core cannot hold the engine's `createdToken`, whose literal is banned outside `destroy.go` (`destroy.go:120-133`).
   - `Mutations` holds only `fabriclayout.Mutation` entries (`internal/fabricengine/mutation.go:23-29`), with no tokens.
   - Today the per-verb steps structs, which D3 removes, carry the token.

   In the Add rollback, the inverse runner therefore gets nothing it can present to the gate. Fix: drop "ownership tokens" from bullet 1, and state that a new engine-private token store beside the mutation record is added, keyed by the creation the inverse action names.

3. **MEDIUM, design — `decision-record.md` D7 "each lock's interleaving", and the D2 criterion "refuses or acts on the value another process wrote between the two phases".**
   Running exported verbs concurrently cannot place a write between a verb's pre-lock and under-lock reads. The test then passes or fails by timing, against the no-flake testing rule. The record names no ordering mechanism, such as a hold on the lock or a phase hook. Fix: name how the test orders the write, through an existing exported lock or seam.

4. **MEDIUM, design — `decision-record.md` D1, "Config, remote URL and hooks path reads run in-process"; D2's in-process config bullet; D4.**
   - `InstallPostCheckoutHook` asks git `rev-parse --git-path hooks` because that answer honours `core.hooksPath` (`internal/fabricengine/hook.go:59-62`).
   - `gitrepo`'s go-git reads use the repository's local config only (`remote.go:43` "go-git's local config"; `repo.Config()` sites).
   - So an in-process hooks path read gives the wrong directory when `core.hooksPath` is set at global or system level, and the hook lands where git does not look.
   - `gitrepo` has no config or hooks-path method today, against the Constraints' "existing go-git reads".
   - Fix: keep the hooks path, and any layered config key, as a git read through `gitrepo`, and count it in pull's cap. Or pin which config scope each in-process read covers.

5. **NIT, consistency — `decision-record.md` D1, pull's process list.**
   The reanchor commit is listed under the code side, but it commits the weft snapshot on the records side (`internal/fabricengine/pull.go:665`). Fix: move it to the records side; the count stays 10.

**Tool calls**
1. `executor.go` `runRule` and `fabriccore` `Action`: to walk D3's action and runner inputs.
2. grep of `pull.go`: to walk pull's read and effect sequence for D1 and D2.
3. grep for spawn sites and `LYM_FIXTURE_GIT`: to walk D1's process attribution.
4. grep of `fabriccore/pull.go` `Ahead`/`Behind` uses and owed tips: to check D2's count replacing the lists.
5. `primeAheadByOwedTips`: to walk pull's owed-tips step.
6. `Mutations` struct: to check where D3's tokens would live.

No throwaway repository was created.
