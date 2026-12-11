```yaml
lens: fix-proposal
outcome: reported
```

I challenged the F1 proposal, the two doc lines added in `internal/boardengine/doc.go`: does any case make them wrong?

no findings

- **"releases nothing" holds.** The replay save at `internal/boardengine/replay.go:614-616` is `assignHandles` and then `store.Save()`. The grep found only one caller of `releaseUnparkedRaddleParts`, the direct write at `internal/boardengine/board.go:208`. The only other release call, `ReleaseRaddleParts` from `internal/loomcli/raddlewiring.go:268`, is the raddle run's step 4 for beam shapes, not the replay.
- **"stays draft until someone releases it by hand" holds.** Once the replay has merged the lifted park, no later direct write lifts that park again. So `releaseUnparkedRaddleParts` never fires for that part. Parking and then lifting it again by hand would release it, and that is still a hand action.
- **Nothing else breaks.** The FileRaddle doc comment and `internal/loomshed/doc.go` are untouched, and neither says the replay releases anything.

No throwaway repositories created.

Tool calls:
1. Read `internal/boardengine/replay.go:570-625` and grepped the callers of both release functions. My context held only the line number of the replay save, not its body or the full set of release callers.
