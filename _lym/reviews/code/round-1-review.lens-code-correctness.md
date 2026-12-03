```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the catch-up diff.

**List: each function or branch, the case I ran, and whether it is correct**

- `readRunForCatchUp`, pair present, code worktree on its branch: `Detached` is false, the sides loop is unchanged, and `Ahead` is read as before. Correct.
- `readRunForCatchUp`, pair present, detached with a marker (lym's own detach): `Detached` is false. `HasUnpushed` on the detached code worktree folds the `@{u}` GitError into true, so `Ahead` is true and `PushOwed` runs; the pair push leaves the code side owed and starts the pusher, as before. Correct.
- `readRunForCatchUp`, pair present, detached by hand: `Detached` is true. `Ahead` is always true, because `HasUnpushed` folds the detached `@{u}` failure into true. The run is skipped. Correct for the pair, but the prime's records push is skipped too (finding 2).
- `readRunForCatchUp`, `ReadDetachState` fails (`git status`, head read or marker read): the error returns from `ReadRun`, and `CatchUp` aborts for every run (`catchup.go:101-104`). This is a new failure surface that reads untracked and dirty paths the catch-up never uses (finding 4).
- `readRunForCatchUp`, no pair here: no detach read, `Detached` is false. Correct.
- `CatchUp`, `OwnedElsewhere` and detached by hand: the `HandOver` branch comes first, and `HandOverOwnedElsewhere` → `pushOwedRunCommits` → `PushRun(prime, pair, …)` fails on the detached HEAD. The failure is joined, the catch-up fails and stays owed, and the hub schedules nothing (finding 3).
- `CatchUp`, `Ahead && Detached` owned here: listed in `OwnedHere` and `Detached`, not pushed, pause intents applied, no error. Correct.
- `CatchUp`, `Detached` but not `Ahead`: unreachable, given the `HasUnpushed` folding. It would fall to `default`, which is harmless.
- `reportDetached`, nil `slugs` on the first success: `listed` is empty, nothing is posted, and `catchUpDetached` becomes an empty map. Correct.
- `reportDetached`, the same slug listed on two successes: one notice, then a skip. Correct.
- `reportDetached`, listed, then not listed, then listed again: forgotten, then posted again. Correct.
- `reportDetached`, a failed catch-up in between: not called, so the memory is kept. Correct.
- `catch-up` → `catchUpSucceeded`: a detached slug is in `OwnedHere`, so its per-run memory is dropped and the run gets a full pass. Correct.
- The pass-scoped catch-up (`battencli/catchup.go:54`, `catchUpRun`) with the run detached by hand: the catch-up now succeeds and `report.Detached` is ignored, so the pass proceeds and nothing is noticed (finding 1).

**Findings**

1. **MEDIUM**, design, `internal/battencli/catchup.go:54` (`catchUpRun`). A detach made while the dobby is running is never reported. The notice is posted only from the dobby's own owed catch-up (`internal/dobbyengine/catchupwait.go:75`). A run detached mid-run, which is the case the entry describes, is met first by its pass's own scoped catch-up (`wire.go:951`). That catch-up now succeeds, ignores `report.Detached` and owes the dobby nothing. Before the change, the same pass exited `PassExitCatchUpRefused`, which owed the dobby's catch-up (`passes.go:618-619`). Now no notice goes out until some unrelated event owes a dobby catch-up, and the entry asks for the detached run to be reported once. Evidence: `catchup.go:50-62`, `catchupwait.go:62-76`, `passes.go:618`.
2. **MEDIUM**, design, `internal/battencli/catchup.go:271-276` with `internal/dobbyengine/catchup.go:118-120`. A detached run also skips the prime's records push. `pushOwedForCatchUp` pushes `prime`'s records first, through a separate `seams.Push(prime, prime, …)` that does not touch the pair's code worktree. The `Ahead && Detached` branch skips all of it. When the detached run is the only one ahead, or the only run in scope as in a pass's own catch-up, the prime's records commits stay local after a "successful" catch-up, and no pusher is started. The summary's "The prime's records still go out with any other run's push" holds only when another run is ahead. Evidence: `catchup.go:310-322`, `dobbyengine/catchup.go:118-120`.
3. **LOW**, design, `internal/dobbyengine/catchup.go:112-117`. A detached run owned elsewhere still fails the whole catch-up. The `OwnedElsewhere` case runs before the detached check. `HandOverOwnedElsewhere` → `pushOwedRunCommits` pushes the pair with `PushRun(prime, pair, …)`, which fails on the hand-made detached HEAD. The failure joins into the catch-up error and keeps it owed hub-wide, the defect the entry names. Evidence: `pairteardown/handover.go:313-317`, `handover.go:355-360`.
4. **LOW**, design, `internal/battencli/catchup.go:271`. `ReadDetachState` runs a full `git status` (`allDirtyPaths`) on every pair's code worktree on every catch-up, though only `Detached` and `Marker` are used. A failure of that unneeded status read now aborts the catch-up for every run (`dobbyengine/catchup.go:101-104`), and it adds a status scan per run. Evidence: `fabricengine/detach.go:131-151`.

No throwaway repositories created.

Tool calls:
1. `grep` for the pass catch-up caller, plus `internal/dobbyengine/catchup.go:80-140`: my context lacked the `CatchUp` switch order and the caller of `c.catchUp`.
2. `internal/battencli/catchup.go:30-95`, plus `HandOverOwnedElsewhere`: my context lacked `catchUpRun`'s handling of the report and the hand-over's push.
3. `pushOwedRunCommits`: to confirm the hand-over pushes the pair's code worktree.
