```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or documents it, then checked whether the diff leaves any of that wrong.

**Per change, the set found**

1. **New `RunView.ChildDriving` field** (`internal/dobbyengine/passes.go:68-70`).
   - The listing record gets it automatically: `recordListing` in `internal/dobbyengine/listing.go:51` writes the RunView as untagged JSON, and readers of that record tolerate an unknown key. Covered.
   - `recordListing` compares listings with `reflect.DeepEqual`, which sees the new field without any change. Covered.
   - `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` gains a `childDriving` reading. Covered.
   - No other test or fixture builds or asserts the field; my search outside the two changed tests found none. Covered.

2. **`planPass` gives a driving child no pass on a probe tick alone** (`passes.go:214-224`).
   - The `planPass` doc comment and the new bullet in `internal/dobbyengine/doc.go:90-94` are updated. Covered.
   - `TestPlanPass` gains rows for it. Covered.
   - `doc.go:64` says a change the watch misses "reaches an unchanged run at the next probe tick". That still holds: the dobby re-reads every run in-process on each probe tick, and only the pass is skipped. Covered.
   - In `internal/battenshed/innerrun.go`, the `Call` doc (around lines 413-425) says the next pass runs the Call again. That still holds. Covered.
   - `internal/battenshed/doc.go:108` says "every probe pass releases the parent lock record". That still holds, because a run that a parent lock record names keeps its probe passes. Covered.
   - Every other mention of probe ticks in `doc.go` (lines 80, 252, 302, 332 and 592) describes the dobby's own in-process steps, which keep running at the probe interval while `busy` is set. Covered.
   - My searches of `docs/`, the specs and the stencils found no prose saying the dobby passes a running run on every probe. Nothing to change there.
   - The batten-watched marker sync is **not covered**; see finding 1.

3. **`busy` stays set while a child drives** (`passes.go:307`; comments at `loop.go:559` and `passes.go:262`).
   - `nextWait` (`wake.go:85`) and `d.inFlight` (`loop.go:929`) read it. The comments match the code.
   - `PATTERN-daemon-wakeups` still holds: the loop keeps waking at the probe interval and never faster than once a second.
   - No test drives this branch. That belongs to the correctness and holistic review, so I raise it as nothing here.

4. **New wait-reason text in `runningStep`** (`innerrun.go:896`).
   - Nothing else holds or asserts the old or the new text: no test, doc or stencil. Covered.
   - The text is imprecise about the parent-lock case; see finding 2.

5. **`childDriving` in `internal/battencli/dobbyreads.go:503-513`.**
   - It parses lock records only through `parentlock.Store.List` and `runLockRecord`, so `PATTERN-sole-parsers` holds.
   - `dobbyreads.go` is 893 lines, under the 1000-line limit.
   - `innerrun.go` is 1273 lines, above the limit, but the diff only swapped one string and its line count is unchanged, so the length ratchet is not broken.

6. **Commits.**
   - Commit effc4769 carries a `Root-Cause:` trailer. Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and neither needs one: no check was loosened, and no PATTERN entry is changed or departed from.
   - The test file's header line names the new reading. Covered.

**Findings**

1. **MEDIUM**, class `design`, at `internal/dobbyengine/passes.go:221` (the skip), which leaves the probe-pass sync of the batten-watched marker in `internal/battenshed/innerrun.go:1258` (`refreshWatched`) undone.
   - Each Run-Shed pass resyncs the batten-watched marker through `MarkWatched`. Without probe passes, a driving child's marker no longer follows changes in whether its notices reach the driver's parent between status writes.
   - Evidence:
     - `internal/battencli/wire.go:826-831`: `markBattenWatched` writes or removes the marker according to `noticesReachDriversParent`.
     - `internal/battencli/notices.go:43`: `runParentRecorded`, whether an orch strand is recorded, can change while the run is under way.
     - `internal/loomcli/drivewiring.go:371` and `internal/sheddriver/drive.go:865` and `:1112`: the Go driver reads the marker at every stop for `facts.Watched` and for its hand-back.
     - `internal/battenshed/doc.go:103-106` describes the InnerRun row as keeping this marker.
   - The change description's "Design decisions" lists what a probe pass still does for a run but leaves this out.

2. **LOW**, class `consistency`, at `internal/battenshed/innerrun.go:896`.
   - The new reason says the dobby re-checks the child "on each probe while no driver holds the child". A run that a parent lock record names also keeps its probe passes while its driver holds the child.
   - The reason therefore understates when probes recur, and disagrees with `internal/battencli/dobbyreads.go:505-512` and `internal/dobbyengine/doc.go:91`.

**Tool calls**

1. Searched for the old wait-reason text and for probe-pass prose across the repository, because the manifest held no search of the affected text.
2. Read `internal/dobbyengine/doc.go:60-100`, searched for `continue pass`, and listed the `pattern/` files that mention probes, because the parent read only the diff hunk of `doc.go`.
3. Searched `internal/battenshed/doc.go` and `docs/overview.md` for probe prose, and read `battenshed/doc.go:95-110`, because neither file was read before.
4. Searched `docs/overview.md`, the specs and the stencils for continue-pass prose, to confirm that no reference doc covers it.
5. Searched docs for continue-pass mentions, other tests for `ChildDriving`, and `PATTERN.md` for the wakeups entry, to complete the set of readers.
6. Counted the lines of the changed files, for the `PATTERN-file-length` check.

I created no throwaway repositories.
