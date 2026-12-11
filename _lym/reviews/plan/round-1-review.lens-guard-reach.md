```yaml
lens: guard-reach
outcome: reported
```

Lens task: guard-reach, checking whether each guard, refusal or branch the cards add can be reached from a real entry point.

**Per guard: reachable or not**

- **Card 2, `CheckSquashedChain` mismatch checks** (length, kept-prefix SHAs, tip tree, group trees, Rest fields): reachable only through a faulty rebuild (an import bug or the `beforeImport` hook). D3 asks for exactly these checks, so they are not dead guards.
- **Card 2, baseline effective-day refusal**: reachable in production. With `Kept==0`, it fires when the baseline group's last commit is dated before its predecessor (clock skew between machines). Only the baseline is at risk: day folds match by trailer value in `ChainFoldsDay` (`internal/fabriccore/boltsquashday.go:64-75`).
- **Card 2, nothing to fold**: reachable, whenever every unfolded commit is inside the window.
- **Card 3, `ErrInvalidSHA` on `from` or a tree**: reachable by a direct call. It is the same boundary check the other `gitrepo` methods make.
- **Card 3, name or email holding `&lt;`, `&gt;` or a newline**: the card says no input reaches it. This is a fail-loud invariant guard, so it is exempt.
- **Card 3, scratch-ref delete on every return path**: reachable on a failed stream or an unreadable mark.
- **Card 4, `HeadRef` detached means expire nothing**: **not reachable**. `realignBolt` only gets a base from `judgeBoltRealign`. That function returns empty facts on a detached HEAD (`internal/fabricengine/boltrealign.go:69-80`), so `RealignBase` is "" and the caller replays instead of realigning. This holds for all three callers (`runners.go:445`, `originreconcilemoves.go:295`, `pushclassified.go:1055`).
- **Card 4, skip a ref the store does not hold**: reachable for `refs/remotes/origin/HEAD` in a clone made without it. The board branch, its tracking ref and HEAD always exist at that point; the realign has just read the tracking ref's reflog.
- **Card 4, the two-repository-only `refs/remotes/origin/HEAD` step**: reachable in both layouts' flows.
- **Card 4, expire only after `runReplay` returns no error**: reachable. A conflict returns `ErrReplayConflict` and a dirty tree returns `ErrReplayDirty`.
- **Card 4, recurrence check**: every move onto a rewritten origin goes through `realignBolt`, so no move is left unguarded. A board kept on the ordinary replay holds its old history on purpose.
- **Card 5, SkipGit or SkipPush returns `BoltSquashNothing`**: reachable through `EnvSyncOptions`.
- **Card 5, push error or pull skip returns `BoltSquashFailed`**: reachable (network failure, a dirty board, or a board that stays diverged).
- **Card 5, step 2 divergence abort**: reachable. A board that stays diverged after the pull is already a pull skip in step 1. Step 2 catches the other cases: a local board commit made after the pull, or origin moving between the pull and the step-2 fetch. In the test, the `afterPull` hook reaches it.
- **Card 5, step 2 read errors**: reachable. Examples are a failed fetch, and `UpstreamSHA` returning `ErrNoUpstream` on a board with no upstream, which `Pull` passes through silently. The card names no outcome for these, but card 7 reads a report with no outcome as `BoltSquashFailed`, so the branch is handled.
- **Card 5, no group returns `BoltSquashNothing`**: reachable.
- **Card 5, check abort**: reachable through the `beforeImport` hook in the test, and in production through a faulty rebuild or card 2's baseline refusal.
- **Card 5, lease refusal**: reachable. It fires when a board push from another machine lands between steps 2 and 4; in the test, the `beforePush` hook does this.
- **Card 5, non-lease refusal**: reachable (protected branch, auth refusal).
- **Card 5, step 5 pull error or skip with the outcome kept as squashed**: reachable (a dirty board).
- **Card 5, recurrence check**: the leased push is the only force-shaped push, and the check runs on the read-back chain after the hook. No unguarded recurrence.
- **Card 7, nil `BoltSquash.Squash` runs no job**: reachable. Every non-prime dobby has it nil.
- **Card 7, nil `BoltSquash.Enabled` reads as off**: **not reachable in production**. Card 8's `hubBoltSquash` sets `Enabled` and `Squash` together.
- **Card 7, nil `Owner` reads as owned by no other machine**: **not reachable in production**. `Owner` is wired for every dobby (`internal/beamcli/dobbydeps.go:492-508`).
- **Card 7, `Owner` reports elsewhere**: reachable. A prime dobby on a non-owner machine keeps ticking while its hand-over is failing, under an adopt hold, and between probes (`internal/dobbyengine/handover.go:62-80,97-102`).
- **Card 7, switch off, hub paused, or a read error**: reachable.
- **Card 7, due states** (`DoneDay` today, no attempt yet, an earlier day, the hour passed): all reachable.
- **Card 7, attempt still in flight**: reachable on a slow network.
- **Card 7, report with no outcome**: reachable through card 5's step 2 read errors.
- **Card 7, event records only on a changed outcome or day**: reachable.
- **Card 8, `LoadConfig` error is the step's error**: reachable.

**Findings**

1. NIT · design · `_lym/plan/04-realign-reflog-expiry.md`, Intent ("a detached HEAD expires nothing"). `expireRealignedReflogs` plans a branch for a detached HEAD, and that state cannot occur where it runs. `realignBolt` runs only with a base from `judgeBoltRealign`, which reads nothing on a detached HEAD, so the caller replays instead. Evidence: `internal/fabricengine/boltrealign.go:69-80` and `:98-110`; `runners.go:445`.
2. LOW · consistency · `_lym/plan/07-dobby-daily-squash.md`, Seams. The card carries D4's no-prime-owner bound on the nil-`Owner` branch ("a nil Owner reads as owned by no other machine, so a hub with no prime owner lets every machine try"). `Owner` is never nil in production, and the no-owner case runs through the wired `Owner`. There, `boardengine.OwnedElsewhere` returns false for an empty owner. The bound holds, but through code the card does not name, and the nil branch it names is dead. Evidence: `internal/beamcli/dobbydeps.go:492-508`; `internal/boardengine/owners.go:223-225`.
3. NIT · design · `_lym/plan/07-dobby-daily-squash.md`, Seams ("a nil BoltSquash.Enabled reads as the switch off"). This guards a state production never produces: card 8 wires `Enabled` and `Squash` together in `hubBoltSquash`. That makes it handling for a scenario that can't happen; only a hand-built test receiver reaches it. Evidence: card 8 Intent; the `internal/beamcli/dobbydeps.go:665` prime block.

I created no throwaway repositories.

Tool calls:
1. Read `boardengine.OwnedElsewhere` and `dobbyengine` `probeOwner`/`handOver`, to settle whether the owner-elsewhere state can occur inside a prime dobby's tick, and what an empty owner reads as. The manifest held only the `Owner` wiring, not these functions.
