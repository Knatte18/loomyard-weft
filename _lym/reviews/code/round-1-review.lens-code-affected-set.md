```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what reads it or describes it, and report anything the diff leaves stale.

**What each change affects, and whether the diff covers it**

1. **The new `starter.spawn` signature, `func(Target) error` with `spawnOrHost`.**
   - Callers: `newStarter` and the `startFake` in `start_test.go`. Both are updated.
   - Covered.
2. **The extra `network` parameter on `pusherDeps` and `pusherVerbDeps`.**
   - Callers: the pusher verb, `runPusherInProcess`, `pusher_test.go`, `pusherfamily_integration_test.go`, `parentpush_integration_test.go` and `notifystamp_integration_test.go`. All are updated.
   - The test expectations now include `Context: context.Background()` in the `RunPush` rows.
   - Covered.
3. **The new `InProcess` key in the holder record.**
   - Readers: `endHolder` and `readHolderState`. The key is optional, so records written before it still read.
   - The takeover integration test gains a row for it.
   - The background `PATTERN-pair-remote.md` (lines 26 and 28) and `runpusher/doc.go` (lines 27 and 28) are updated.
   - Covered.
4. **`PushPrimeCodeTip` now admits through `AdmitContext`.**
   - Its doc comment is updated. The other `AdmitContext` sites (`bolt.go:187`, `bolt.go:368`, `pushanchored.go:231`) already worked this way.
   - Covered.
5. **The new `pauserecord.GateCoveredContext`.**
   - Its only caller is `runPusherInProcess`. `GateCovered` now delegates to it.
   - `pauserecord/doc.go` does not list it, but the package doc names no `GateCovered` either, so nothing there goes stale.
   - Covered.
6. **Dobby starts now run hosted pushers (the behaviour change).**
   - Docs that describe it:
     - `beamcli/doc.go`, `loomcli/doc.go`, `docs/overview.md` and the `PATTERN-pair-remote.md` background are updated.
     - `runpusher/doc.go` is updated only in part: lines 1 and 35 are not (finding 1).
     - `boardengine/doc.go:667` is not updated (finding 2).
   - `PATTERN.md` has no line naming a pusher process. `PATTERN-child-processes` is not touched, since a hosted pusher starts no process.
7. **The pusher verb's help text.**
   - "dobby tick" is dropped from the starters, which matches the change.
   - The way-forward constants `pusherResolveWayForward` and `pusherHubWayForward` still say a dobby tick starts the pusher. That is still true, because the tick starts it in process.
   - The line about a failed rescue alarming the orch was dropped (finding 3).
8. **The study preamble and its index entry.**
   - `status: acted-on` is a valid status. The index outcome does not open with a status word, which is right for an `acted-on` study (README lines 27 and 35–37).
   - Covered.
9. **Declared PATTERN changes.**
   - The directive declares none, and the diff does not edit `PATTERN.md`. Nothing to raise.
10. **Commit trailers.**
    - No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
    - None is needed: the test edits add context arguments, and `parentpush_integration_test.go` swaps its inline closure for `pushRunRecords`, which has the same body. No check is loosened.

**Findings**

1. **LOW, consistency.** `internal/runpusher/doc.go:1` and `:35` were not updated for hosting.
   - Line 1 still opens "Package runpusher is the background process that brings one worktree's run commits to origin in order".
   - Line 35 still says "Start and StartIfAhead spawn the pusher verb, `lym loom pusher`, when every start condition holds".
   - In a process that hosts its pushers, `Start` spawns no verb (`start.go` `newStarter` uses `spawn: spawnOrHost`). Lines 55–57 add hosting, but these two lines still state the old contract without qualification.
2. **LOW, consistency.** `internal/boardengine/doc.go:667` still says "The write starts `lym loom pusher --board`".
   - A board write made inside the dobby now reaches `spawnOrHost` and runs the board's pusher on a goroutine, with no `lym loom pusher --board` process (`runpusher/inprocess.go` `spawnOrHost`).
3. **LOW, consistency.** The pusher help (`internal/loomcli/pusher.go`, `pusherCmd` Long) dropped "A rescue that fails alarms the orch once per divergence; one deferred by an unreachable origin or a held lock does not."
   - Commit `92e3d5e` gives the reason as keeping the help "under its cap". The Goal does not ask for this.
   - The rule is still stated at `internal/loomcli/doc.go:395` and `pattern/PATTERN-pair-remote.md:67`. Only the help's own account of rescue alarms loses it, including the note that a deferred rescue does not alarm.

**Tool calls**
1. grep for the dropped help sentence, and for pusher-process wording across docs and pattern files: the manifest held no doc-wide search.
2. grep for pusher mentions in `PATTERN-owner-machine.md`, `boardengine/doc.go`, `runpusher/doc.go`, `PATTERN.md`, `PATTERN-child-processes.md` and `PATTERN-pair-remote.md`: those docs were not read in the manifest.
3. sed of `boardengine/doc.go:660-670`, grep of the research README's status rules, grep of `pauserecord/doc.go`: to check the board-pusher doc, the preamble rules and the pause-gate doc.
4. sed of research README lines 25–45, grep of the pause-read docs: the full preamble rule for the `acted-on` index outcome.

I created no throwaway repositories.
