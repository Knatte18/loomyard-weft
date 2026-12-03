```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked every reader, test, doc and rule affected by the diff's changes to the arbiter in-flight marker and to `settleExisting`.

**Per change, the affected set**

1. **`settleFresh` writes the marker before `Shuttle.Start`, with an empty `StrandGUID`.**
   - `settlerRefusal` (`internal/loomcli/circling.go:253-269`) reads only `found` and `Deadline`. It now sees the hold while the agent runs. Covered.
   - `circling_test.go` fakes (`internal/loomcli/circling_test.go:110`) supply the marker directly. Not affected.
   - `arbiterInFlightFrom` (`internal/battencli/wire.go:159-177`) and its use by `arbiterHolds` (`internal/battenshed/notice.go:381-398`): a strandless marker matches no live reed row. Reed rows always carry a GUID (`internal/reedengine/directory_test.go:19-39`), so the marker reads found but not alive, and the notice hold stays off while `Start` blocks. Before the diff this window had no marker at all, so nothing regresses. The same root cause is left unfixed here (finding 2).
   - `TestArbiterInFlightFrom` (`internal/battencli/wire_test.go:190`) has no strandless row. It is still correct for what it states.
   - The `loomengine.ArbiterMarker` type doc ("exists while an arbiter of the run may be live", `internal/loomengine/arbiter.go:264`) still holds.
   - The tackler marker and `readTacklerAsArbiterMarker` are untouched. Not affected.
   - Stencils, `pattern/` files, `PATTERN.md`, `docs/` and `specs/` hold no text about the arbiter in-flight marker; my grep over `.md`, `.tmpl` and `.yaml` found none. Covered.
2. **Start failure and record failure remove the marker.** The callers `seam.go:26`, `loomcli/arbiter.go:43` and `sheddriver/drive.go:830` treat a `Settle` error as a hand-back. They need no change. Covered.
3. **`settleExisting` treats a strandless marker as not owned.** The only reader is in the same function, and `extendDeadline` returns early on an empty guid. The `TestCall_Rerun` rows all write markers with a strand, which is the code-tests lens's to judge. No out-of-package reader is affected.
4. **`doc.go` and the `recordStartedArbiter` comment.** No other doc describes the marker lifecycle. `doc.go`'s new claim is checked in finding 1.
5. **Commit messages.**
   - `160b9f6e0` carries a `Root-Cause:` trailer naming the defect the diff removes: the marker was written after `Start` returned.
   - `716db71e3` needs no trailer.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers appear.
   - The changed unwritable-marker case keeps its claim ("stops the started arbiter and refuses", `wantRunStops: 1`), so the check is not loosened.
6. **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

**Findings**

1. **LOW, consistency.** `internal/shedarbiter/doc.go:18-20` says "The in-flight marker stands from before the agent starts until the call's envelope is written." The code doesn't bear this out.
   - `finish` removes the marker before it writes the envelope (`internal/shedarbiter/call.go:526-533`).
   - Several post-start exits return an error while the marker still stands, and no envelope is written:
     - a failed stop in `recordStartedArbiter`'s failure branch (`call.go:339-341`);
     - `stopRunAndHandOn`'s failed stop (`call.go:408-410`);
     - an `extendDeadline` write error (`call.go:372-375`);
     - `conclude`/`handOnWith` errors, including `withdrawClosedDecision` (`call.go:436-439` and `509-512`).
   - **Fix:** state the lifetime as "until the call settles the stop, or for as long as a failed stop may leave the arbiter live".
2. **LOW, decision.** At `internal/battencli/wire.go:172`, the strandless marker `settleFresh` now writes (`internal/shedarbiter/call.go:327`) never reads alive. So `arbiterHolds` (`internal/battenshed/notice.go:387`) holds no parent notice for the whole time `Start` blocks. By the summary's own root cause, that can be the arbiter's entire session (`_lym/landing/summary.md:13-18`).
   - This is not a regression, but the batten notice hold stays blind to a running arbiter for the same root cause the diff fixes for the circling verbs.
   - The board entry asks only about the verbs, so leave the code and defer to the parent: it can file a board note for the notice hold.

No throwaway repositories created.

Tool calls:
- grep of `.md`, `.tmpl` and `.yaml` files, `pattern/`, `docs/` and `specs/` for text about the arbiter marker: my context lacked any doc or stencil search.
- read of `TestArbiterInFlightFrom` and reed `DirectoryRow` GUIDs: my context lacked that test and whether a live row can carry an empty GUID.
