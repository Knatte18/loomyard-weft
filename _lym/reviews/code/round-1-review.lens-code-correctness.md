```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function or branch the diff adds or changes with one concrete input.

**Functions and branches**

- `creelengine.openingSlug`:
  - Ran `[operator] held fix-login: waits` and got `fix-login:`, with the trailing colon. **Incorrect.**
  - Ran `[operator] severe halt fix-login Build/3:` and got `fix-login`. Correct.
  - Empty input, no marker and a half phrase each give `""`. Correct.
- `creelengine.recordSlackPost`:
  - A nil recorder returns at once. Correct.
  - A receiver other than the relay returns at once. Correct.
  - A first line of 250 runes is cut to 200 runes. Correct.
- `creelengine.post`:
  - A failed store records nothing. Correct.
  - The interrupted-then-store-failed path records nothing. Correct, since nothing was stored.
- `creelengine.readPeer` and `gone`:
  - EINVAL gives `pidfd -1, reaped true`, and `gone` reports true. Correct, since the peer pid is a tgid and EINVAL means it was reaped.
  - ENOPROTOOPT gives `gone` false, as before. Correct.
- `dobbyengine.noteHalt`:
  - An empty `Halt.Key` records nothing. Correct.
  - The same key on a second tick or after a restart records nothing. Correct.
  - A failed `UpdateState` records nothing and is retried on the next tick. Correct.
  - An empty `Settle` is written as "unstamped". Correct.
  - A running child reads no key, because `recordedHalt` returns zero. Correct.
- `dobbyengine.eventText`:
  - A line with no leading `[` comes back unchanged. Correct.
  - `[x]y`, with no `] `, comes back unchanged. Correct.
  - `[dobby triage] …` is stripped. Correct.
- `chaseStall` (orch chase branch):
  - Under `full`, when `sendOrch` returns `ErrNoOrchStrand`, a `chase` event is recorded with the chase line although no chase went out. **Wrong record.**
  - A send that succeeds records the event. Correct.
- `chaseStall` (stall post branch) and the severe halt post in `severeRun`: a failed Slack post records nothing, and a successful one records once. Correct.
- `startFirstPass`, `concludeIntake`, `startIntake`, `postTriage` and `settleLandNotices`:
  - Each records after its act succeeds. Correct.
  - When `postTriage`'s state write fails, it still records. Correct, since the line was posted.
- `configcli.layerEvents.record`:
  - An empty board dir records nothing. Correct.
  - A file absent before and after gives nil against nil, which are equal, so nothing is recorded. Correct.
  - An unreadable file records nothing. Correct.
- `setChecked`: a rolled-back write returns before `record`. Correct.
- `editLocal`: the snapshot is taken before the edit, and an abort returns before `record`. Correct.
- `setHubWide`:
  - When the closure never ran (skipped), `snapshotted` is false and nothing is recorded. Correct.
  - A failed commit after a good write records an event; the file stands and the next sync commits it. Correct.
  - The inner `before` shadows the outer one but leaves it unchanged. Correct.
- `editHubWide`:
  - When the closure never ran, the file still matches the snapshot, so nothing is recorded. Correct.
  - A file changed during the edit, or one that fails to load, sets `writeErr`, so nothing is recorded. Correct.
- `hubevents.ConfigChangeDrafts`: an unparsable side gives one event naming the module. Correct.
- `hubevents.oneLine`: `"a\n  b"` becomes `"a b"`. Correct.
- `hubreconcile.reconcileWorktree`, worktree layer:
  - The success path records. Correct.
  - A failed commit that still landed records. Correct.
  - A restore path, such as a merge in progress, records nothing. Correct.
  - An empty `files` list still records. Correct.
- `hubreconcile.reconcileWorktree`, local layer:
  - The walk applies results of other layers too: `walk.go` `if result.Layer != configengine.LayerWorktree { continue }` comes after the apply.
  - `snapshotConfig` reads only `ConfigDir(anchor)` (`_lym/config`).
  - `LocalFile` lives under `ScratchDir(anchor)` (`.lym/config`, `configengine/layers.go:160`), so `prior` never holds it.
  - `configChangeDrafts` skips any path `prior` did not capture. **A local-layer rewrite by the walk records nothing**, which contradicts `hubreconcile/doc.go`'s Events section.
- `hubreconcile.reconcileHubWide`:
  - A skipped write leaves `primeBefore` empty, so nothing is recorded. Correct.
  - A failed write restores the board and records no board events, while the prime's `beam.yaml` change is recorded. Correct.
- `carryBeamTaskSettings` and `carryAutonomyFull`:
  - They record after the carry, even on error. Correct, since the files stand.
  - They have the same blind spot as above for local files: they capture only `ConfigDir`.
- `loomcli.addGotoWhy`:
  - The spec is armed in PersistentPreRunE before the RunE wrapper reads `prior`, so the hook chains. Correct.
  - A nil `c.location` records nothing. Correct.
  - When `prior` fails after the move was written, the event is recorded and the verb fails. Acceptable, since the move landed.
- `battencli.addGotoWhy`: `prior` is nil for batten. Correct.
- `circlingVerb` and `finalizeCirclingVerb`:
  - Each records only after a successful record write. Correct.
  - `continue` and `accept` share one `why` variable, but only the invoked command parses its flags. Correct.
- `resumeFromRunState`: both successful wakes go through `succeedAfterWake`, which records. The plain `succeed` answer changes nothing and records nothing. Correct.
- `recordAddEvent`:
  - A call with `aheadAlign` set records nothing. Correct.
  - Every refusal before it returns early. Correct.
  - A failed commit whose amendment landed records. Correct.
- `recordReplaceEvent`: records after `landReplace` succeeds. Correct.
- Batten cancel:
  - An EndOnly report records nothing. Correct.
  - A failed `cancelRun` records nothing. Correct.
  - `--remove` is worded as "cancel --remove". Correct.
- `tendercli` pause with `--hold`:
  - When the entry was already paused, the hold reason is set and the hold is recorded. Correct.
  - `Pause` can fail with "record the pause intent" after the hold entry is already written (`tenderengine/pause.go` ~189). The verb then fails and records no event although the hold stands. **A missed record**, minor.
- `tendercli` resume: `slugHeld` read before the resume, combined with the slug being in `report.Resumed`, records "hold lift". Correct.
- `tendercli.slugHeld`: an unreadable record reads as no hold. Correct.
- `sheddriver.recordSettle` and `appendSettle`:
  - A failed append leaves the seam uncalled. Correct.
  - A nil seam is skipped. Correct.
  - `handOverTo` keeps its earlier behaviour. Correct.
- `SettlementText`: an empty target adds no suffix. Correct.
- Driver wirings: the loom wiring's `runID` resolves to the worktree name, which equals `seedSlug`. Correct.
- `beamcli.dobbyEventRecorder`: an empty actor is filled and a set one is kept. Correct.
- `boardengine.RecordEvents`: zero drafts return early inside `Append`. Correct.

**Findings**

1. **MEDIUM**, design, `internal/creelengine/slackpost.go:56-62` (`openingSlug`).
   - The slug keeps the trailing colon on the line formats lym and the orch actually send: `[operator] held <slug>:`, `[operator] split ready <slug>:`, `[operator] merge ready <slug>:` and the no-key `[operator] severe halt <slug>:`.
   - The event therefore names entry `<slug>:`, which matches no board entry.
   - Evidence: `contracts/orchrole/role-autonomy.md:68,183,209,220`.
   - The table rows in `internal/creelengine/slackpost_test.go:22-24` use slugs with no colon, so the test misses it.
2. **MEDIUM**, design, `internal/hubreconcile/events.go:41-62` with `internal/hubreconcile/walk.go:670-690` (`snapshotConfig`).
   - The snapshot reads only `ConfigDir(anchor)`, but local override files live under `ScratchDir(anchor)` (`internal/configengine/layers.go:160-161`).
   - `configChangeDrafts` drops any file `prior` lacks, so a local-layer rewrite by the walk or a carry records no event.
   - This contradicts `hubreconcile/doc.go`'s claim that local override files are recorded in the local layer.
3. **LOW**, design, `internal/dobbyengine/severe.go:589-592` (`chaseStall`).
   - Under `full`, `ErrNoOrchStrand` still records a `chase` event carrying the chase line, though no chase was delivered.
   - The record says an act happened that did not.
4. **LOW**, design, `internal/tendercli/cli.go:233-239`.
   - When `tenderengine.Pause` returns an error after writing the hold entry, at the intent-record failure in `internal/tenderengine/pause.go` ~189, the hold stands but no event is recorded.

No throwaway repositories were created.

**Tool calls**

1. `configengine.ChangedKeys` signature, `shedrun.ResolveRunID`, the `LocalFile` and `ConfigDir` paths, the tail of `walk.go` from line 466, and resume's `output.Ok` sites: the manifest lacked these definitions.
2. resume.go lines 52-66, the `PullThenCommitWritten` doc and the `sendOrch` returns: to check the non-wake success path, whether the write closure retries, and the `ErrNoOrchStrand` source.
3. `seedSlug`, and `runID` in `drivewiring.go`: to check whether the driver's settle events name the same slug as the verbs' events.
