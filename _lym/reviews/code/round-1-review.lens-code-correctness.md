```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

- `prePushCheck.guard`, owned stop: the entry is `EntryOwnedElsewhere`. It posts, returns `pushStop`, and the pusher ends with CheckStop. Correct.
- `guard` → `pushPastStop`, rescue sides empty: a parent-branch stop, with the run not yet paused and then already paused. It pauses, posts once, returns nil, and `clearCheckStop` runs. Correct.
- `pushPastStop`, rescue sides `[code]` on an `EntryStopped` own-code divergence while the records side is ahead and level-able. It returns `ErrRescueOwed`, and `attemptPush` returns before `deps.Push`. The records commits never reach origin, either on their own branch or on a rescue branch. **Wrong.**
- `pushPastStop`, rescue seam returns `(nil, ledger read error)`: it returns `ErrRescueOwed` saying "rescue push failed". No alarm is posted. Acceptable.
- `pushPastStop`, every rescue push fails, for example auth or an origin refusal of class other. No alarm about the divergence is ever posted; there is only a log line. **Wrong against "a divergence raises an alarm".**
- `rescueRunTips`, no known name, push OK, ledger `Update` fails. It returns the pushed rescue with opened=true, the alarm is posted, and the error says "the rescue push failed". The next attempt finds no name, so it opens a new branch and alarms again. This repeats each attempt while the ledger write fails. **Wrong, minor.**
- `rescueRunTips`, a known name from an earlier divergence that a merge settled, with the entry still standing. The entry stands because the pair stayed ahead, or `settleLevelEntry` kept it for HeldRecords, Dropped, HandOvers or Landings without clearing `Rescues`. On a new divergence, the new tip descends from the old rescue tip, so the push fast-forwards the stale branch, opened=false and no alarm is posted. **Wrong.**
- `rescueRunTips`, known name, `ErrRescueMoved`: it reopens with an empty name and the same `now`. The new name differs from the old, which was opened at an earlier second. Correct.
- `PushRescue` with the tip unchanged: the push is up to date and returns nil. Correct. A detached code worktree uses the marked branch name and HEAD. Correct.
- `PushRescue` on a single-repository hub's records side: the name is mapped through `originNamespaceAt`. The alarm names a bare `rescue/<branch>/<stamp>`, which origin holds under the records namespace, not `refs/heads`. Misleading, minor.
- `stopReason`, `EntryStopped` with an own branch both dirty and diverged. It rescues the diverged side, but `entry.WayForward` is the first stopping own branch's way forward, which may be the dirty branch's fix. The alarm then pairs the rescue branch with an unrelated way forward. Minor.
- `stopReason`, `EntryEnded` with `landed()` erroring: the verdict is zero and the push goes. Unchanged. Correct.
- `movedPastSides` with a busy records branch plus a diverged code branch: it returns `[code]`. Correct.
- `attemptPush` with `ErrRescueOwed`: `clearCheckStop` runs, then `recordAttempt` marks the attempt owed, doubles the interval and sets `LastFailure`. Correct.
- `pushUntilLevel` / `isOwed`: the rescue error is read as owed and the loop goes on. Correct. After three attempts the same cause text logs a Warn on every attempt. Log noise only.
- `TargetRefused` on a beam pair holding a `not_fast_forward` record from a refused push that slipped between check and push. `RefusedPushStands` stands, so the pusher stops and no start is allowed. The beam's own branches get neither a push nor a rescue until the way forward runs. **Wrong against "nothing stops commits reaching origin".**
- `refusedPushStands(rescued=true)`: it filters all three classes before `fabriccore.RefusedPushStands`. Correct.
- `readPause`: a hub entry gives runPaused=true and holds=false, and a Bolt hold gives holds=true. Correct.
- `pusher.go` `SetGateExemptAll` on a pair pusher: it exempts every live entry, Bolt holds included. A Bolt hold placed mid-attempt no longer holds that attempt's reconcile or push at the gate; only the next attempt's `PauseHolds` read sees it. Minor.
- `RescueBranchName`: UTC stamp; branch names with slashes are fine. Correct.

**Findings**

1. BLOCKING, design. `internal/runpusher/run.go:630-634`, with `internal/loomcli/prepush.go:351-364` and `prepush.go:412-420`.
   - When one side of a pair diverges, the guard rescues only that side and `attemptPush` returns before `deps.Push`. The other side's local commits are neither pushed nor rescued while the divergence stands.
   - Example: an amend on the code branch keeps every records commit of the run off origin, which is the reported incident's shape.

2. MEDIUM, design. `internal/loomcli/prepush.go:128-139`, with `internal/runpusher/run.go:530-553` and `run.go:509-523`.
   - Nothing clears `Entry.Rescues` once a push lands. It survives in entries that stay ahead or that `settleLevelEntry` keeps for held, dropped, hand-over or landing work.
   - A later divergence whose tip descends from the old rescue tip fast-forwards the stale rescue branch with opened=false, so no alarm is posted.
   - The summary's claim "the ledger forgets it once the pair is level" does not hold for kept entries.

3. MEDIUM, design. `internal/loomcli/prepush.go:351-363`.
   - When the rescue push fails on every attempt, for example on an auth or origin-rule refusal, the divergence raises no orch alarm at all; it is only logged.
   - The old path alarmed on a stop. The decision record says a divergence raises an alarm.

4. MEDIUM, design. `internal/runpusher/targetreads.go:118-121`.
   - A beam pair still reads `not_fast_forward`, `rewound` and `gone` refusals. One such refusal, recorded by a push that slipped between the check and the push, ends its pusher and holds every later start.
   - From then on, nothing pushes or rescues the beam's own branches until a person runs the way forward.

5. LOW, design. `internal/loomcli/prepush.go:146-158`, with `prepush.go:355-363`.
   - When the ledger write fails after a successful rescue push, the run alarms as opened, then opens a new rescue branch and alarms again on every attempt.
   - The returned error misreports the failure as "the rescue push failed".

6. LOW, design. `internal/loomcli/prepush.go:356` and `internal/fabricengine/rescue.go:117-124`.
   - On a single-repository hub's records side, the alarm names `rescue/<branch>/<stamp>`. Origin holds it under the records namespace, not as a plain branch, so the named branch is not found where it reads.

7. LOW, design. `internal/loomcli/prepush.go:405`, with `internal/fabriccore/originjudge.go:202-210`.
   - The rescue alarm takes `entry.WayForward`, the first stopping own branch's way forward. When another own branch also stops, for example a dirty one, the alarm may name that branch's fix instead of how to settle the divergence.

8. LOW, design. `internal/loomcli/pusher.go:110-113`.
   - `SetGateExemptAll` lets the pair pusher's git calls pass a Bolt hold too, not only a pause of the hub.
   - A hold placed mid-attempt no longer holds that attempt's reconcile or push. Only the next attempt's `PauseHolds` read stops the pusher.

Tool calls:
- `sed -n 185,260p internal/gitrepo/push.go`: read `PushCommit`'s rejection and tracking-ref behaviour, which the manifest named but did not show.

No throwaway repository created.
