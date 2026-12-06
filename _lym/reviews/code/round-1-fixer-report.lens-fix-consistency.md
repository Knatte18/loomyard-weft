```yaml
lens: fix-consistency
outcome: reported
```

no findings

Checked the narrowed-session wording in every `.md` file and `doc.go`, and the farm listener start sites:
- `internal/runpusher/doc.go:26`, `internal/hubgeom/doc.go:30-32` and `internal/areaengine/doc.go:62` agree with the new `PushPair`/`PushPrimeRecords` guards and the farm refusals.
- The `docs/overview.md:1114` rewrite and the `pattern/PATTERN-pair-remote.md:25` addition match those docs, and I found no other file that still says only "creel or dobby".
- The farm listener start sites outside the two verbs keep their own check: `gatecli/pair.go:419` covers the gate call's path in `run.go`, as the review asked, and `farmssh.go:328` only wraps `ensureFarmListener`.
- `peers.go`: `errPeersNarrowed` is the only reason value from `readRecord`. The list verb's `peersNarrowedReason` in `readPeer` is unchanged and consistent.

Calls made (1 of 6):
1. One grep for "narrowed" across the `.md` files and `doc.go` files, plus the `startListener` and `ensureFarmListener` call sites in `internal/gatecli`. My context held only the files the fixer read, not their sibling docs or the other listener call sites.

No throwaway repositories created.
