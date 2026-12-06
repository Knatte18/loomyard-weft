```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set for stale twins and cross-references that disagree with it.

no findings

- **Pusher rule:** every statement that a narrowed session starts "only its own pair's pusher" now also says "and the board's". That covers `internal/runpusher/start.go:67`, `internal/runpusher/doc.go:26`, `pattern/PATTERN-pair-remote.md:25` and `docs/overview.md:1115`. The `PushPair` comment at `internal/tendercli/deps.go:140` agrees. No other file still has the old wording.
- **Farm listener refusals:** `internal/gatecli/pair.go:152` and `:422` still refuse a narrowed session unconditionally, which is right because they start the listener. `docs/overview.md:1115` ("a creel, dobby or farm listener start refuses") holds, because the narrowed `farm start` refusal now applies only when no listener is live. The listener start itself still refuses.
- **PATTERN.md line:** `PATTERN.md`'s `PATTERN-closed-area` line says a narrowed session starts no hub-wide daemon that needs more than its pair and the Bolt checkout. The board pusher fits that, since it needs only the Bolt checkout.
- **Test row:** the runpusher row `ANarrowedSessionStartsTheBoard` matches the new `start.go` condition. The `ANarrowedSessionReadsNothingForThePrime` row still holds.
- **ErrSpawnSkipped docs:** the `spawnOwed` doc and the `PushPair` and `PushPrimeRecords` field docs now carry the contract. `PushOwed` returns `false, nil` rather than the sentinel, which is what `pairsToPush` expects, and its doc needs no change.

Throwaway repositories created: none.

Tool calls (2 of 6):
1. Grep across `*.go` and `*.md` for the old pusher-rule and narrowed-daemon wording. My context did not hold the repository's other mentions.
2. `git diff main` of `PATTERN.md` and `internal/loomcli/peers.go`, plus a grep for "narrowed" in the gate-farm docs, `farmdoc.go`, the hubgeom doc and the pattern files. I needed to see whether twin text lived in files the fixer did not touch.
