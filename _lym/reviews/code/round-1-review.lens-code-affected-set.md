```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything outside the touched lines that each change forces.

**Per change, the set found and whether it is covered**

1. **New `Paths.CaptureMarker` field and file `.lym/drift/capture-marker.lock`.**
   - Readers: `Active` (covered in the diff).
   - Path test: `internal/driftengine/config_test.go:598` checks that ephemeral paths sit under `.lym/drift/`. Its map leaves out `CaptureMarker`. Under the rubric, a missing test for one case is no finding.
   - Rules: `PATTERN-lym-files` is met, since the path goes through `lymdirs.DotLymDirName` and the lock goes through `internal/lock`. `PATTERN-code-conventions` is met, since the literal appears once, in the one declarer of drift paths.
   - Docs, stencils, `pattern/`: no mention of the path. Covered.
2. **`RunCapture` and `CaptureCurrent` hold the marker shared, with a blocking `AcquireReadLock`.**
   - `PATTERN-daemon-wakeups` lists the drift capture waits that poll. The new acquire is a kernel-blocking `flock` that only an instant probe contends, not a polling loop, so no entry is needed. Covered.
   - Other `AcquireReadLock` users are unrelated. No affected member.
3. **`Active` now also probes `CaptureMarker`.**
   - Caller: `internal/loomcli/looparm.go:248` (`agentActivityFor`). The behaviour is correct. Its doc comment at `internal/loomcli/looparm.go:223` lists the activity sources as "a held drift capture lock or compare marker". That list now omits the capture marker, which is what makes a queued capture read as activity. Stale: finding F1.
   - Test: the `internal/loomcli/reviewstatus_test.go:558-566` table has rows for a held capture lock and a held compare marker, and none for a held capture marker. A missing case is no finding. The engine tests cover it.
4. **Other `CaptureLock`-only probes stay unchanged.** These are `StartCapture` (`spawn.go:125`), `baseline.go:106`, `awaitCaptureEnd` (`wait.go:29`), `readStatus` `capture_held` (`driftcli/cli.go:428`, `:444`, asserted at `capture_integration_test.go:258`/`:267`) and `verbStatus` (`driftcli/wiring.go:108`, field doc at `verbs.go:26`). Each still describes the capture lock alone, which keeps its meaning. Their docs and assertions stay correct. Covered.
5. **Package doc and function docs rewritten (`doc.go`, `capture.go`, `paths.go`).**
   - No `pattern/` file, `PATTERN.md` entry or doc outside `docs/research` restates "slot before any lock".
   - `pattern/PATTERN-daemon-wakeups.md:46`/`:52` describe capture-lock polling, which is unchanged. Covered.
6. **Commit messages and departures.**
   - Commit `370684f6f` has no `Pattern-Departure:` trailer.
   - Its `Root-Cause:` trailer names the defect the diff removes: no marker during the slot wait, and `Active` probing only the capture lock and the compare marker.
   - The directive declares no PATTERN changes, so no landing check applies.
   - No stencil changed.

**Findings**

- **F1** — LOW, class `consistency`, location `internal/loomcli/looparm.go:223`.
  - Summary: the `agentActivityFor` doc lists what reads as activity: "a held drift capture lock or compare marker". It now leaves out the held capture marker. That marker is what `driftengine.Active`, called at `looparm.go:248`, newly reads for a capture queued for its gate slot.
  - Evidence: `internal/loomcli/looparm.go:223`, and `internal/driftengine/spawn.go` `Active`, whose probe list is `p.CaptureMarker, p.CaptureLock, p.CompareMarker`.
  - Fix: change the list to "a held drift capture marker, capture lock or compare marker", or to "a drift capture or compare running or queued for a slot".

I created no throwaway repository.

Tool calls:
1. grep of `pattern/`, `PATTERN.md`, `docs`, stencils and specs for the capture-lock, compare-marker and slot-ordering wording. My context held no doc or rule-file search.
2. grep for readers of `Active`, `capture_held` and `CaptureHeld`, the `config_test` path map, and other `AcquireReadLock` users. This finds affected readers beyond those the manifest named.
3. grep of `looparm.go` and its loomcli test for drift mentions. My context held only `looparm.go:235-265`, not its doc comment or its activity test.
4. Read of `internal/loomcli/looparm.go:215-229` to quote the stale doc comment word for word.
