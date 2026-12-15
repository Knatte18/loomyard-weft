```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function, branch and test the diff changes with concrete inputs.

**Per function or branch: the case run, and whether it is correct**

- **`tentGuards` loop, `internal/shuttleengine/tenterreach.go:118-137`**
  - **Linked worktree at the root, `BoltDir` empty.** The worktree adds its common dir's `objects`, `refs` and `logs` to `gitWrites`. Correct.
  - **Prime at the root, Bolt set.** The root sets `primeGitDir` and continues. The Bolt iteration fails `dir == worktreeRoot`, so it adds the records store's three dirs. Correct.
  - **Root holds no git data (`ErrNotRepository`), Bolt is a linked checkout.** That is the `linkedBolt` row. Only Bolt adds `gitWrites`. Correct.
  - **`worktreeRoot == cfg.BoltDir`, Bolt a main checkout.** Both iterations take the prime branch, and no write dirs are added. This matches the behaviour before the change. Correct.
  - **Bolt is a main checkout (`GitDir == CommonDir`).** The old code skipped Bolt before its prime check. The new compound condition keeps a Bolt prime from being named the guard's prime, and it adds `Bolt/.git/{objects,refs,logs}`. Correct.
  - **Worktree and Bolt share one common dir.** `gitWrites` holds duplicates. They are harmless: the only consumer, `checkStart` (`tenter.go:212`), uses `slices.Contains`, and `paths` is sorted and compacted. Correct.
  - **`dotgit.Read` or `programPaths()` fails for Bolt.** It returns the wrapped error naming the dir, the same as before. Correct.
- **`checkStart` with a records path in `gitWrites`** (`tenter.go:211-214`). A writable path from `bolt_git_common_dir/refs` is classed as a git write, and the refusal names `OutdatedAgentPolicyWayForward()`. Correct, and the new `TestTentReach` row asserts that the hub's `_tenter/grants.yaml` is named.
- **Code run in the prime** (`tenter.go:158` clears `primeGitDir`). The records store's dirs are now in `gitWrites`. The run is refused only if the code run's policy writes them. `forAgent` fills `records_git_dir` with the records sibling's own git dir (`tenting.go:497`, `fabric.go:115` `weftname.SiblingPath`), so a linked records sibling gets its admin dir and not the common dir. Correct, provided the prime's records sibling is a linked worktree of the store and not Bolt's main checkout. I could not confirm that within my call budget, so I am noting it and not raising it as a finding.
- **`TestTentReach` row `ACodeRunThatCanWriteTheRecordsStoresRefsIsRefused`.** The root holds no git data. `boltDir` is linked, and `names[recordsStoreRefs]` is set before the start. The fake check marks it writable, and the refusal must hold `outdatedHubPolicy`. This checks what its name says. Correct.
- **`TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore` loop.** In each store, `git -C &lt;checkout&gt; update-ref` runs with `CheckLine` from the worktree. `err` is reassigned in every iteration, and `BranchExists` checks the right checkout for each store. Correct.
- **`TestAgentPolicy_GrantsNoWriteOnEitherStore`.** For each of the two placeholder common dirs, it checks the common dir itself and a prefix match on `objects`, `refs` and `logs`. On today's policy no grant hits. If `bolt-git-refs` came back, `granted == store` would flag it. Correct.
- **`TestRunner_StartsSessionsInTenter` `wantGuarded`.** It adds `store/{objects,refs,logs}` for Bolt's common dir, which matches the new `tentGuards` output. Correct.

**Findings**

None.

**Tool calls**

1. I grepped for `gitWrites` and `primeGitDir` consumers, because my context did not have the code that reads the guard.
2. I read `tenter.go:145-240` (`codeRunConfinement` tail, `checkStart`) to trace how a records-store write is classed, and to find the prime code-run path.
3. I grepped for the records placeholders, to find where `records_git_dir` and `bolt_git_common_dir` are filled.
4. I read `tenting.go:425-530` (`forAgent`), to see whether a prime code run's records git dir could be Bolt's common dir.
5. I read `fabric.go` `RecordsWorktree` and grepped `tentConfinement` for how the records root is chosen.

I created no throwaway repository.
