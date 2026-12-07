```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-shaped finding (F1, F2, F3, F4, F5, F9, F16).

Unchecked: none. The other findings (F10–F15) are not set-shaped.

**Findings**

1. **LOW**: F1's "both sides are rescued" did not reach several siblings that still say only the tips or branch origin cannot take are rescued.
   - Changed behaviour: `internal/loomcli/prepush.go` `stopReason` now rescues both code and records, including a side origin could still take.
   - Stale text:
     - `internal/fabriclayout/pushtypes.go:56`: "A rescue branch carries the local tip of a pair's branch that origin cannot take". The `Rescue` type doc just below was updated; this one was not.
     - `internal/pushledger/ledger.go:65`: "carry the tips of the target's branches origin cannot take".
     - `internal/runpusher/doc.go:48` and `internal/runpusher/run.go:66`: "The guard pushed the tips origin cannot take to rescue branches".
     - `internal/runpusher/start.go:66`, `internal/runpusher/targetreads.go:103` and `internal/fabricengine/snapshotpushowed.go:184`: "pushes that/the branch's tip to a rescue branch". These are incomplete rather than false.

No other gaps:
- **F2:** every `PushRescue` caller passes the slug.
- **F3 and F16:** I found no remaining non-test text in `internal` or `pattern` saying a hub pause holds a pair's push.
- **F4:** both clear sites the finding names are covered.
- **F5:** the "posts no alarm" claim is gone from the places I saw.
- **F9:** all three rescued refusal classes have rows.

Throwaway repositories created: none.

Tool calls:
- grep for hub-pause-and-push wording: my context did not show which other files state it (F3, F16).
- grep for rescue and paused wording: my context did not show every sibling description (F1, F5).
- grep for `PushRescue`/`Rescues`/check constructors and stop/pause wording: needed the full caller and writer set (F2, F4, F3).
