```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or documents it outside the changed lines. One member is left wrong.

**Per change, the set found:**

- **`QueueReport.Hold` meaning.** A hold can now lift before the holders end, once a live trim brings the caches under their bound.
  - `lymnet/farmwire/runmessages.go:255`, the `Hold` doc comment: **not covered**, see Finding 1.
  - `internal/gateslot/chooser.go:417`: on a held farm, the farm wait estimate still calls `queue.holdUntilLastEnd()`. That is an upper bound on the new behaviour, and the answer key does not ask to change the farm estimate. Covered as is.
  - `internal/gateslot/chooser.go:315`, `farmHasFreeSlots`: covered, unchanged meaning.
- **Hold text** (`"trim: &lt;cause&gt;; new runs wait for a live trim ..."`). Covered.
  - `lymnet/farmserve/ramroot_integration_linux_test.go:316` asserts by prefix only, and the prefix is unchanged.
  - `internal/gatecli/farm_test.go:180` uses its own literal and does not depend on the suffix.
  - `scheduler_test.go` checks the prefix.
  - The integration test's 2 MB blob is new, so its mtime is after the grant minus 1 h. The live trim keeps it, and the test's hold still happens.
- **`rootGauge` interface** (`pressure` now returns `rootPressure`, new `trimLive`). Covered. Its implementers are `ramRoot`, `noRoot` and the test `fakeRoot`, all updated. The other `newScheduler` callers are `serve.go:375` and the connection, peerruns, update and runsession tests. Their fakes have `pastMark` and `over` false, so no background trim starts.
- **New `itemBuildFile` kind from `goEnvToolchain.cacheItems`.** Covered.
  - `removeItem` falls back to `os.Remove`, which is correct for this kind.
  - `TestCacheItemsOfEachLanguage` row updated.
  - The `serverToolchain.cacheItems` doc in `language.go:32` is still accurate.
  - The other toolchains keep `itemFile`, so a live trim never touches them. That matches the docs.
- **`chooseTrim` signature.** Covered: its callers are `removeLeastRecentlyUsed` and `TestChooseTrim`, both updated.
- **`ChoiceRecord.LocalOverrun` / `local_overrun` key.** Covered.
  - Field written in `Record` and logged in `farmroute.go:340`.
  - `localPickLine` in `farmchoice.go:753-763` renders `LocalRunSec` as "a run of"; it is now the scaled expected run time, which is what the run was weighed on.
  - `omitempty` keeps the record readable by older binaries, as PATTERN-tolerant-records requires.
- **`localWait` signature and `medianWall`/`median` split.** Covered; the only callers are in `chooser.go`.
- **Package docs.** Covered.
  - `lymnet/farmserve/doc.go` was updated.
  - `internal/gateslot/doc.go:95-98` was updated.
  - `docs/` has no text on the farm's hold or trim trigger. The farm-trim lines in `docs/research/farm-build-store-timing.md` describe past runs, and `docs/dotnet-hub.md:122` still holds.
- **Repository rules.**
  - PATTERN-network-module holds: `farmserve` gained only the `time` import.
  - PATTERN-file-length holds: `chooser.go` is 558 lines, `scheduler.go` 572, `trim.go` 408.
  - PATTERN-tolerant-records holds: the new key is optional.
  - No declared PATTERN changes, so none to land.
- **Commit messages.** Both carry `Root-Cause:` trailers that name the defect each fix removes. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed: no assertion was loosened, and `chooseTrim` rows keep a zero `unusedSince`.

**Findings:**

1. **LOW, consistency**
   - Location: `lymnet/farmwire/runmessages.go:255`
   - Summary: the `QueueReport.Hold` doc says the farm holds new runs "until its holders end". The diff makes a hold lift once a live trim brings the caches under their bound, while runs still hold slots, so the wire type's contract now says less than it should.
   - Evidence: `lymnet/farmwire/runmessages.go:255` against `lymnet/farmserve/scheduler.go:66-68` and `lymnet/farmserve/doc.go:307-308`.
   - Fix: say the hold lasts until a trim brings the caches under their bound or the holders end.

**Tool calls:**
1. Grep for the old hold wording and the readers of the choice-record key: I needed the members outside the diff.
2. Read `farmchoice.go` rendering, the trim lines in `docs/`, the overrun lines in `gateslot/doc.go`, and the `cacheItems` implementers: the renderer and docs were not in context.
3. Read the `language.go` interface docs, the kind assertions in the trim tests, and the readers of the hold string: needed for the new item kind and the hold-text change.
4. Read the `QueueReport.Hold` doc and the chooser's uses of `Hold`: the wire type's doc was not in context.
5. Read `ramroot_integration_linux_test.go:270-340`: needed to confirm its hold assertion survives a live trim.

No throwaway repository created.
