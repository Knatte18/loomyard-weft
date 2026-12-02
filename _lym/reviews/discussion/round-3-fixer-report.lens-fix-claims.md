```yaml
lens: fix-claims
outcome: reported
```

Task: check every claim the D6 and D9 fixes added against the code at HEAD.

**LOW: D9 calls `pullBoltForCatchUp` one of "the dobby's Bolt pulls", but more than the dobby uses it.** The rewritten bullet opens with "in a pull or push `boardengine` runs or in the dobby's Bolt pulls" and then names "the catch-up's `pullBoltForCatchUp` in `internal/battencli/catchup.go`" as the fourth caller that appends.

- `HubCatchUp` builds its `PullBolt` from `pullBoltForCatchUp` (`internal/battencli/catchup.go:142`).
- Besides the dobby (`internal/beamcli/dobbydeps.go:462`), `HubCatchUp` is called from `lym adopt` (`internal/adoptcli/deps.go:103`) and from a batten pass's own catch-up (`internal/battencli/wire.go:1069`).
- An appender inside `pullBoltForCatchUp` therefore also appends from `lym adopt` and from a run's pass.
- The fix is to word the lead as "the catch-up's Bolt pull" instead of claiming the dobby alone.

These claims hold:

- **D6 loop wait.** While a run is in flight, `nextWait` returns 0 and the wait becomes `d.probe`. While idle it doubles up to `idleCeiling` and is floored at `max(wait, d.probe, wakeFloor)` (`internal/dobbyengine/loop.go:722-726`, `948-953`). The longest wait between ticks is therefore the longer of `idleCeiling` and the probe interval, and twice that is a sound gap bound. The text already admits that a tick's own run time adds to the gap.
- **`idleCeiling`** is unexported in package `dobbyengine` (`internal/dobbyengine/loop.go:29`).
- **`notice_probe_s`** defaults to 30s (`internal/beamcli/dobbydeps.go:79`), shorter than `idleCeiling`.
- **D9 "accumulated over every replay the push's retries ran".** `PushRecorded` reruns its replay retry over the push backoff (`internal/fabricengine/bolt.go:133`, `146-147`).
- **`syncBoard` and `pushOwnerCommit`** push through `Bolt.Push` (`internal/boardengine/sync.go:58`) and `Bolt.PushRecorded` (`internal/boardengine/ownerset.go:399`). `pushOwnerCommit` returns early on every failed push (`ownerset.go:399-410`), so the change to "append before returning a failed push's error" lands at a single site. A deferred first attempt runs no replay, so a later attempt has no earlier losses to lose.
- **`pullBolt`** exists at `internal/beamcli/dobbydeps.go:1055`.

Tool calls:
- A grep for the callers of `HubCatchUp`, `syncBoard`, `pushOwnerCommit` and `pullBolt`, and for the push calls in `sync.go` and `ownerset.go`. My context did not show those callers or call sites.
- A read of `internal/boardengine/ownerset.go:385-429` to check `pushOwnerCommit`'s retry loop against the failed-push append claim. My context had not shown that file.

I created no throwaway repository.
