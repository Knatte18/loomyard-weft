```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, I looked for everything outside its lines that calls, reads or describes it.

**Affected set per change**

1. **Push summary threshold restarts at a wake** (`pushsummary.go`)
   - Covered: `Threshold` and `pushSummary` comments, `dobbyengine/doc.go`, the `template.yaml` key comment, `TestPushSummary`. The producer in `beamcli/dobbypushsummary.go` is unchanged and still right. The `PushPeriod` comments in `state.go` still hold. `contracts/stencils/autonomy/autonomy-kind-notice.md` only names a push summary, so it is unaffected.
   - Not covered: the `NoticeAfter` and `PushNoticeAfterKey` comments (finding 2).
2. **New `pauserecord.WokeWithin`**
   - Covered: `pauserecord/doc.go` and both callers (`pushsummary.go`, `landingnotice.go`). The import set is unchanged (standard library only).
   - Not covered: the `State.Sleeps` comment (finding 3).
3. **Outage notice held back, and new `Deps.WokeRecently`**
   - Covered: `deps.go`, `landingshed/doc.go`, the `gateUntilJudged` comment, wiring in `landingdeps.go`, `intentionallyNil`, the batch table test, the seams step. All three callers of `gateUntilJudged` keep its signature. `docs/overview.md:2337-2338` and `PATTERN-landing.md` describe the regating and held lock, not the notice's timing, so both still hold.
   - Not covered: the log text of `pushTimingOf`, which now has a second caller (finding 1).
4. **Notice closure moved to `landingnotice.go`**
   - Covered: the `orchcli` import is gone from `landingdeps.go`, and the ratchet entry of 1017 matches the file's line count.
5. **`answererEntry.Held` removed, notice never mailed on a hand-on**
   - Covered: `relayengine/doc.go`, `docs/overview.md`, comments in `answerer.go` and `wait.go`, `answerer_test.go`. The comments in `mailbox.go` on `Tick` and `forwardPost` still hold. `relayer_quiet_test.go` covers the wait path, which did not change. `mailBatched` still has a caller in `releaseWaits`. `PATTERN-run-relay` does not mention this notice.
   - Record shape: I found no other reader of the entry's `held` key, so an older record's key is harmless.
6. **Line removed from `dobbyengine/doc.go`**
   - Covered: the bullet on `Deps.Land` still says the step writes a land request that the pawl run consumes.
7. **Stencils, declared PATTERN changes, commit messages**
   - No stencil changed, and the search found none describing the changed behaviour.
   - No PATTERN change is declared, and none is needed.
   - The three behaviour commits carry `Root-Cause:` trailers and the seam-list commit carries `Loosened-Check:`. There is no departure trailer to judge.

**Findings**

1. **LOW, consistency**, `internal/loomcli/landingnotice.go:47`
   - Summary: `wokeRecently` reuses `pushTimingOf`, whose warnings are written for the pusher. When the fabric config does not load, a landing logs "loom pusher: fabric config not loaded, pushing on the default timing". In fact the grace is zero and the outage notice goes out at once. Values raised to the floor are also logged as "loom pusher: …".
   - Evidence: `internal/loomcli/pusher.go:372-387`. The other failure branches in `landingnotice.go` say "so no wake of the machine is known".
   - Fix: make the helper's messages neutral about the caller, or load the config in `wokeRecently` with its own warning.
2. **NIT, consistency**, `internal/fabricengine/config.go:28` and `:83`
   - Summary: the comments on `PushNoticeAfterKey` and `PushTiming.NoticeAfter` still say only how long a push stays owed before a notice. The value now also restarts at each wake and sets the grace for the landing gate's outage notice. `template.yaml:8` was updated, but these were not.
   - Evidence: `internal/fabricengine/config.go:28-29,83-84` against `template.yaml:8`.
   - Fix: add the wake meaning to both comments.
3. **NIT, consistency**, `internal/dobbyengine/state.go:30`
   - Summary: the `State.Sleeps` comment says the intervals are "for the idle clocks of the runs it drives". They now also gate the push summary and, read from another process, a landing's outage notice.
   - Evidence: `state.go:30-31`, `pushsummary.go:154`, `landingnotice.go:42-47`.
   - Fix: drop the purpose clause from the comment.

**Tool calls** (3 of 6; no throwaway repository created)
- Search of contracts, docs, pattern and config or package docs for the notice, outage and threshold wording: my context lacked the stencil and spec hits.
- `relayer_quiet_test.go`, notice assertions in `finalize_integration_test.go`, and other readers of the answerer entries: not in context.
- `PushPeriod` in `state.go`, the push summary seam in `loop.go`, the all-clear wording in docs, and the `PushNoticeAfterKey` lines: my context held none of these but the last, which I re-read for its exact comment.
