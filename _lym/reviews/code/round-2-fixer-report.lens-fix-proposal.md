```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the F1, F2 and F3 proposals as carried out.

**1. MEDIUM: F1, `internal/runpusher/targetreads.go` `TargetRefused` (`if t.Pair`)**

A beam pair with a recorded `not_fast_forward`, `rewound` or `gone` refusal no longer gets its landings settled while its branch stays diverged.

- `restartHubPushers` passes `runpusher.TargetRefused` to `settleIfRefused` (`internal/beamcli/dobbydeps.go:363-367, 650`). Before the fix, such a beam target went to `settleRefusedParent` → `SettleRefused`, which runs `prepareParent` and `settleLandings` and pushes nothing (`internal/runpusher/parent.go:733-754`).
- It now starts the pusher instead. A beam pair's pusher has `Guard = check.guard` (`internal/loomcli/pusher.go`, `pusherDeps`, `if t.Pair`).
- On a diverged own branch the guard returns `ErrRescueOwed`, and `attemptPush` returns before `settleParent` (`internal/runpusher/run.go:643-647` against `:660-669`).
- Concrete case: a beam holds a landing that origin already has, or has under another commit, and its branch is diverged with a refusal recorded. The done write, the drop and the reset past the dropped commit are then made by neither path for as long as the divergence stands. The reset may be the very step that would end it.

The proposal covered the start gate and `parentPushState`, but not this third reader of `TargetRefused`.

**2. LOW: F1, `internal/runpusher/doc.go`, "A refused parent target starts no pusher; SettleRefused settles it once its way forward ran."**

The sentence is now false for a beam parent refused with one of those three classes. `TargetRefused` reads it as not refused, so its pusher starts and `SettleRefused` is not called for it.

**F2 and F3:** no findings.

- For F2, PR-Review's `PushTask` stop still halts through `pushHalt` → `landingHalt` (`internal/landingshed/finalize_pr.go:182-189`), and the record committer still returns nil.
- For F3, I found no case against the wording. `hibernateengine` does hold confirmation while network operations are in flight (`watch.go:576-606`).

Tool calls (no throwaway repository created):
- Read `pusherDeps`, `attemptPush` and `SettleRefused`: the context lacked the beam pusher's guard wiring and the order of guard and parent step.
- Read `settleIfRefused` in `dobbydeps.go`: the context showed its caller but not its body.
- Searched hibernate code for push marks: the context had no hibernate code. It returned nothing decisive.
- Searched for "in flight" in the hibernate and git packages: needed to check F3's claim that hibernate waits out a push in flight.
