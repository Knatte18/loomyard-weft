```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Cases run**
- `hubgeom.NarrowedSession`:
  - No narrowed mark answers `("", false)`. Correct.
  - Mark `1` with strand `ly:pair-slug:darn` answers `("pair-slug", true)`. Correct.
  - Mark set with the strand unset or unparsable: `agentname.Parse` fails and the function answers `("", true)`. Correct as documented.
  - Mark set with a two-segment strand such as `ly:orch` answers `("", true)`. Correct: `hubWideRoles` never narrows such a session, so this case does not occur.
- `hubgeom.RefuseHubDaemonFromNarrowedSession`: not narrowed answers nil; narrowed answers an error that names the daemon and a way forward. Correct.
- `hubgeom.RefuseSpawnOutsideArea`: a narrowed session is refused before any area read; otherwise the flow is unchanged. The creel spawn wraps the refusal as `creel: hubgeom: …`. Correct.
- `gatecli.startFarmListener`: a narrowed session is refused before `MkdirAll` and before the start lock, so nothing is written.
  - The `run.go:211` caller prints the cause and runs the tiers locally. Correct.
  - The `startFarmOverSSH` caller appends `way forward: re-run the same command`, which would mislead. It cannot be reached, because `runFarmStart` refuses first. No finding.
- `gatecli.runFarmPair`: a narrowed session is refused before resolving the working directory, before any config read and before any write. Correct.
- `gatecli.runFarmStart`: a narrowed session is refused after the config read, whether or not a listener is live. **Finding 2.**
- `runpusher.starter.start`:
  - Narrowed with slug `pair-slug`: the own pair proceeds; another pair, the board, the prime and the landing target answer `(false, nil)` without reading anything. Correct as documented.
  - Narrowed with an empty slug: no target starts, not even the own pair. This matches the summary's stated intent.
  - Not narrowed: the flow is unchanged.
- `tendercli` `PushPair` and `PushPrimeRecords`: a narrowed session returns `ErrSpawnSkipped` for another pair and for the prime records. Correct in isolation, but the step before it in the lift runs first. **Finding 1.**
- `tenderengine.recordSpawn`: `ErrSpawnSkipped` records nothing, nil records the spawn, any other error records a failure. Correct.
- `loomcli` `readPeer`, narrowed: answers one `unreadable` reason and leaves the other fields empty. The list verb fills the empty slices. Correct.
- `loomcli` `readRecord`, narrowed: answers `errPeersNarrowed`, and `peersShowVerb` refuses with that reason and its single way forward. Correct.
- `loomcli` `rows`, narrowed: the stat or resolve of another pair fails silently and the peer is treated as nil, so the board recipe is used. No raw error appears. Correct.
- `loomcli` `parentCommits`: reads only the caller's own pair. Correct.

**Findings**

1. **MEDIUM, design. `internal/tendercli/deps.go:141-150` together with `internal/tenderengine/resume.go` `pairsToPush`.** A lift from a narrowed session still lists every other pair as a spawn failure.
   - `pairsToPush` calls `deps.PushOwed(slug)` for each uncovered pair before `PushPair` is ever reached.
   - `PushOwed` is `fabricengine.RunCommitsAhead(pairLocations[slug])` (`internal/fabricengine/snapshotpushowed.go:139`). It reads the other pair's worktree and git state, which the narrowed domain does not grant.
   - The read fails, and each other pair goes into `SpawnFailed` as "reading what the pair owes failed: …". That is exactly the result the `ErrSpawnSkipped` change was meant to prevent.
   - Fix: apply the narrowed skip before the owed read, in `PushOwed` or in `pairsToPush`'s candidate list.

2. **MEDIUM, design. `internal/gatecli/farmssh.go:447`.** `runFarmStart` refuses every narrowed session, even when the listener is live and no listener start is needed.
   - From a narrowed session's gate call with a live listener and no farm connected, `farmStartDue` holds. `startFarmInBackground` (`farmssh.go:504-550`) then touches the start stamp and spawns a detached `lym gate farm start`.
   - The child inherits `LYM_AREA_NARROWED` and refuses at line 447.
   - The farm's server is never started over SSH, and the fresh stamp suppresses every other gate call's background start, the prime's included, for `farmStartRetry`.
   - Before this change, that SSH start ran, and it starts no hub daemon while the listener is live. `startFarmListener` already refuses the listener start on its own.
   - Fix: drop the unconditional refusal in `runFarmStart` and leave the refusal to `startFarmListener`, or skip `startFarmInBackground` in a narrowed session before it writes the stamp.
   - Caveat: this assumes the narrowed domain can write the hub scratch directory where the farm files live (`gatecli/farm.go:322`, `HubScratchDir`). If it cannot, the stamp write fails and the start is only logged.

**Tool calls**
- Read `farmssh.go` lines 480–560 and `farmStartDue`. My context held only the start of `startFarmInBackground`, and I needed what it spawns and how it throttles.
- Read `gatecli/farm.go` `farmPaths` and `fabricengine/snapshotpushowed.go` `RunCommitsAhead`. I needed where the farm stamp lives and what the lift's owed read touches; neither was in the manifest.

I created no throwaway repositories.
