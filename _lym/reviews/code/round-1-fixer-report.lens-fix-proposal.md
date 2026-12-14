```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (fix-proposal lens).

**1. MEDIUM: the F5 bullet in `_lym/landing/summary.md`, "Finalize's done mark now ends as a `transient-stop` too, and the loop re-steps Finalize once instead of failing hard"**

The review's premise, and so this bullet, is false for a normal landing. Finalize writes no `done` when pushes are on.

- `internal/landingshed/finalize_handoff.go:20-22`: `decideHandOff` sets `writesDone: pushSkipped`, and `markTaskDone` is called only under that flag (`finalize.go`, `pushParent`).
- The `pushParent` doc says: "It writes no board `done`, since that write is made once origin holds the landing."
- `pushSkipped` is `fabricengine.EnvSyncOptions().SkipPush` (`landingdeps.go:506`), which reads `FABRIC_SKIP_PUSH`, documented as the "test and CI bypass gate".
- In normal operation `done` is written by the parent's pusher (`internal/runpusher/parentseams.go:133`). That is not a Finalize row, so no `transient-stop` or re-step applies to it.
- Finalize can reach `ErrPushDeferred` only with `FABRIC_SKIP_PUSH=1` while `BOARD_SKIP_PUSH` is unset.

The bullet's headline, "The class covers every board write whose push stays deferred", also overstates. The class applies only to an error that a shed row returns, and the parent pusher's done write is not one.

The older Design-decisions wording, "owner writes, a landing's done mark", concerns timing only and stays true.

**2. LOW: the F3 comment in `internal/loomcli/aheadwiring.go`, "The board write lock that defers the push is held only for the span of another board write or pull, so it passes by itself."**

The proposed replacement names one cause of the deferral and drops the second one that F3's own summary names.

- `retryBoltPush` and `replayBoltOntoUpstream` (`pushclassified.go:1015, 1079`) also report a deferral on an uncommitted change on a replayed path, with the lock free.
- That surfaces as the same `ErrPushDeferred`, so the setter retries it and classes it `board-push`.
- A leftover or hand edit of a board file does not pass by itself, so "so it passes by itself" does not cover that case.

No other findings. F2's wording holds for Dependency-Await and for Ahead-Check's clear-then-set. The F1 assertion is sound and was red-checked. Its routing half stays unpinned, which is the fallback the proposal itself allowed.

Throwaway repositories created: none.

Tool calls, all for code my context did not show:
1. Read `markTaskDone` in `finalize.go` and the `MarkTaskDone` closure in `landingdeps.go`.
2. Grepped the callers of `markTaskDone` and of the pushed board writes.
3. Read the `pushParent` call site in `finalize.go`.
4. Traced `PushSkipped`, `decideHandOff` and `EnvSyncOptions`.
5. Grepped where `pushSkipped` comes from and who calls `MarkTaskDone`.
6. Read the parent pusher's done write in `runpusher/parentseams.go`.
