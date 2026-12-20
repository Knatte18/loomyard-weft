```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix's changed code (fix-code-correctness).

I found no defect in the new branches or callers on the main path. Two edge cases are worth recording, both LOW.

1. **LOW** — `waitsOutRelease` now requires `refusal.deploying`, so a gap between two deploys fails calls at once.
   - Deploy A hits `errCheckoutMoved`: it returns nil with no release, leaving it to the next commit's deploy, and frees the lock.
   - Deploy B takes the lock only after `git status`, fetch, `syncPlugins` and the key read, and may not have started yet.
   - In that gap the peer's refusal is minutes old, far past `farmlisten.RedialGrace`, so a waiting farm-host `verify` call gets `RouteFail` with "no production deploy is running ..., so none is signing the release".
   - The review's focus was two landings in ten minutes. The first version of the change waited through this gap.
   - It follows the goal's "no deploy in flight" wording literally, so it may only need to be stated in the fixer-report or summary.

2. **LOW** — the new failure text in `failPlacement` can be untrue once a release has been signed.
   - The listener record keeps `AwaitsOwnRelease` until the farm reconnects.
   - `ReplaceListener` (`lymnet/farmcore/listener.go`) returns `ReplaceLeave` when `ActiveRuns &gt; 0`, and `startListeners` only warns when a replacement fails.
   - In either case the deploy exits with the release written and the old record still awaiting.
   - A later call then reads `deploying=false` and says "none is signing the release of its lym ... a production deploy here whose release gate passes signs it".
   - It is narrow: `ReplaceLeave` needs an active run on the listener, such as on another peer.

Tool calls:
- Read `internal/lock/oslock/flock_linux.go` and grepped `internal/tenting` and `internal/shuttleengine` for state-dir use: my context lacked how the probe locks.
- Grepped for the listener replacement code: my context lacked where it lives.
- Read `internal/gatecli/farm.go` (replace path) and `farmcore.ReplaceListener`: my context lacked when a listener is left in place.

No throwaway repositories were created.
