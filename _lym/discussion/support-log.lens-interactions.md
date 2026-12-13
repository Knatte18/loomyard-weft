```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked every pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches. Two pairs break (one blocking, one medium), three hold only with a gap, and the rest hold.

**Findings**

1. BLOCKING — D6 × D7 × D8: "own branch only" can be broken through HEAD.
   - D6 checks that HEAD is a symbolic ref to the worktree's own branch, using facts gathered before the operation.
   - D7 then runs a normal `gitrepo` commit or reset, and git follows HEAD again when it runs.
   - D8 leaves the worktree's admin dir `[read, write]`, so the agent can rewrite the `HEAD` file there directly (no shim involved) to `ref: refs/heads/main`, either before the request or between Decide and the git run.
   - The host would then advance `main`. This is exactly the fault the entry exists to close.
   - Fix: the host never follows HEAD. It writes the tree from the index, makes the commit with an explicit parent (the tip Decide read), and moves `refs/heads/<own branch>` with a compare-and-swap update-ref. A reset does the same with an explicit ref and old value. D6/D7 should state this.

2. MEDIUM — D1 × D5: the shim script can point at the wrong lym.
   - D1 rewrites one `git` script under the per-user state dir before each tented start, holding the starter's own lym path.
   - Hubs on one machine, or a hub mid-deploy, can run different lym binaries. Each start repoints every hub's sessions at the last starter's lym.
   - That lym's `gitshim` request may not match the other hub's daemon. PATTERN-strand-broker's client-retry rule then gives retries and a failure on every `git commit`.
   - Concurrent starts also rewrite a script that another session may be executing at that moment.
   - Fix: give the shim dir per hub or per binary (or have the script exec `$LYM_BIN`), and write the script atomically.

3. LOW — D4 × D6: some operations are refused although they never touch the branch.
   - Forwarded `add` and the path form of `reset` write only objects and the index.
   - D6 still refuses them on a detached HEAD or while an operation is in progress, because its HEAD rule covers every operation.
   - The ~70 `checkout --detach` uses in the transcripts make a detached `git add` plausible.
   - Fix: scope D6's HEAD rule to commit and ref-moving reset.

4. LOW — D3 × D6: the wrong refusal message for another checkout of the same store.
   - `git -C <another worktree of the same store>` (the prime, for example) has the same common dir, so D3 routes it to the broker.
   - D6 then refuses it as "directory outside the caller's worktree", not as the grant would.
   - The refusal is correct; only the message misleads.

5. LOW — D6 × D8 ordering: the floor is forgeable until D8 lands.
   - D6's floor reads the origin tracking ref, which only D8 makes unwritable.
   - D8 waits on tenter (the record's only open risk). If D1–D7 land or run before D8, the agent can move its tracking ref and lower the floor.
   - Fix: state that D6's floor bound holds only once D8 is in force, or land the two together.

6. LOW — acceptance criterion for D2 is held by the wrong test.
   - The criterion says D2 is held "in the shim's broad test of PATH resolution", but the claim is about `internal/gitexec`, another package.
   - It holds only if both share one resolver. Name the shared resolver, or the gitexec test that holds it.

7. LOW — D6: no floor is defined when neither a tracking ref nor a parent branch exists.
   - An unpushed beam or prime branch can have neither, and then a reset is undefined.
   - Fix: state that a reset refuses when no floor is found.

**Pairs checked**

| Pair | Result |
|---|---|
| D1 × D2 (shim first on PATH; in-tent gitexec skips the shim dir) | held |
| D1 × D10 (code runs without the shim; in-tent lym verbs write nothing in the code store) | held |
| D1 × D9 (shim dir written outside the tent; check probes it for writing; lym-state grant is read-only) | held |
| D1 × D5 (script's lym binary versus the daemon's broker verb) | broken, finding 2 |
| D1 × D7 ("hook runners reach the shim" versus host commits running no repo hooks) | held |
| D2 × D3 (shim's routing read uses the real git) | held |
| D2 × D10 (lym fabric refusals versus gitexec bypassing the shim) | held |
| D3 × D4 (routing by common dir; records and Bolt store pass through) | held |
| D3 × D6 (`-C` into another checkout of the same store) | held with a misleading message, finding 4 |
| D3 env variable × D5/D6 (forged `LYM_*` misroutes only; the broker places by identity record) | held |
| D4 × D8 (pass-through forms write only the worktree's admin dir) | held |
| D4 × D6 (stage and path reset versus the HEAD rule) | over-refuses, finding 3 |
| D4 `-c`/env refusals × D5 no argv | held |
| D4 `--amend` refusal × shell-guard amend row | held |
| D5 × D7 (synchronous daemon git under freeze; caller blocked on socket) | held |
| D5 daemon down × no fallback to real git | held |
| D6 × D7 × D8 (HEAD file writable between check and commit) | broken, finding 1 |
| D6 floor × pusher writing tracking refs (PATTERN-gitrepo push rule) | held |
| D6 floor × D8 ordering (tenter dependency) | gap, finding 5 |
| D6 floor with no tracking ref and no parent | gap, finding 7 |
| D7 × D9 (freeze plus start check) | held |
| D8 × D10 (gate, farm, board and creel write no code store) | held |
| D8 × acceptance criterion (real git cannot write refs; index write succeeds) | held |
| D9 × D1 (old approved policy refuses until re-approval) | held, as stated |
| D11 × Scope/Out | held |
| Auto-mode "reset may move forward" × D6 own branch | held, bound stated |
| PATTERN changes × D5 caller text | held |
| Acceptance criterion D2 × gitexec | finding 6 |

I made no further tool calls.
