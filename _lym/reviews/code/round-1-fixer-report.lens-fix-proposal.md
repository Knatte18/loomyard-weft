```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens).

**LOW**, F3, `internal/beamcli/dobbysleep.go` (`releasingSleep`, `sleepReleasing`): the threshold tests the sleep the dobby asks for, not how long it sleeps, so a busy hub can pay a release and a full decode about once a second.

Evidence:
- The batten recipe sets `notice_probe_s: 30` (`contracts/recipes/batten-recipe.yaml:83`), which equals `releasingSleep`, and `idleCeiling` is a minute. Every timer sleep between ticks therefore releases, including with runs in flight; only the wake-floor rest of at most 1 s does not.
- `daemon.sleep` in `internal/dobbyengine/wake.go` cancels that 30 s sleep on any watch event or pass exit, and coalesces ticks only to one a second. Under steady events each cycle runs `ReleaseObjectMemory` (a forced GC and scavenge), then the next tick decodes every index it reads.
- The fixer's own runs took 9–35 ms per 100,000 objects. Extrapolated to the 1.34M-object repository, that is roughly 0.1–0.5 s per decode. This is an estimate, not a measurement.
- The constant's comment, "one long enough to be worth decoding the pack indexes again", does not hold for a sleep cut short. The change description only says that such a sleep "costs a decode on the next tick".

I built no breaking case for the other proposals (F1, F2, F4–F8). For F1, the `*object.Commit` values I checked in `CommitContains`, `CommitParents` and `CommitTree` are used only for their fields after the lock is released, so none of those does a lookup outside it. I did not check every `readGoGit` return.

Throwaway repositories created: none.

Tool calls:
1. One `sed`/`grep` over `blobread.go`, `merge.go`, the batten recipe and `dobbyengine/loop.go`: my context lacked the callers that use returned commits and the dobby's probe and ceiling values.
