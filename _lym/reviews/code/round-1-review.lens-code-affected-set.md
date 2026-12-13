```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what each change forces outside the lines it touches.

**Affected set, per change**

- **New `Launch.GuardedLinks` field (engine.go).**
  - Writers: Claude `Prepare` and `OpenLaunch`. Covered.
  - Codex launch (`codexengine.go:333`) sets only `GuardedPaths`. It makes no shared links, so this is covered.
  - Readers: `launchWithTenter`→`checkSessionStart`. Covered.
  - No launch manifest or parity code reads `GuardedPaths`/`GuardedLinks` outside shuttleengine. A grep found only shuttleengine and engine files. Covered.
- **New `RunState.GuardedLinks` key `guardedLinks` (rundir.go).**
  - Writers: run.go launch, relaunch.go, accountrelaunch.go. Covered.
  - Readers: TentingChanged, tenterAcceptsRestart, repairGuardedLinks/repairRecordedLinks. Covered.
  - The key is `omitempty`, so it fits tolerant-records. Covered.
- **`checkSessionStart` refuses on a wrong link and probes targets (tenter.go).**
  - Callers: launchWithTenter (prepareLaunch, relaunchForReprompt, Open), TentingChanged, tenterAcceptsRestart.
  - Its own doc is updated. The `launchWithTenter` doc, which enumerates the refusals, is not updated (finding 3).
  - Existing tests (`tenter_test.go:64`, `tentingrestart_test.go:67`, `accountrelaunch_test.go:502`) pass `GuardedPaths` without links, and their behaviour is unchanged. Covered.
  - No test asserted the old refusal of a registered account's links, so no test was left stale.
- **Repair at session end (finalize, stopRecorded).**
  - Callers of stopRecorded: StopStrand, stepstop, attach `removeSupersededStrands`. All reach the repair. Covered.
  - Callers of StopStrand: the reedcli/orchcli brokered ops, `strandbroker` end, sheddriver, dobby, webster, gatefixer, landingshed, and others. They run on runners whose notifier is mostly unset (finding 1).
  - The `Runner.notifier`/`SetNotifier` docs and the doc.go `# Notices` section are left stale (finding 2).
- **Repair line and refusal text.**
  - The way forward, `lym claude account register &lt;n&gt;`, re-runs cleanly on a registered number: `updateRegistry` dedups through `sortedNumbers` (accountregistry.go:101-126), and `linkSharedEntries` links a missing entry. Covered.
  - shuttleengine is not a module bound by PATTERN-refusal-way-forward, and the refusal names no denied form.
- **doc.go paragraphs.**
  - Naming Claude here follows the precedent at doc.go:73. Covered.
  - The new paragraph's placement splits an existing rule (finding 4).
  - No PATTERN.md entry, `pattern/` file, `docs/` file or `contracts/specs` file describes the start guard's account-link refusal. A grep of docs and pattern found nothing, so no stale rule document.
- **Commit message.**
  - The `Root-Cause:` trailer names the defect the diff removes: the probe of the links as redirectable paths. Covered.
  - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and no declared PATTERN changes, so there is nothing to land.
- **Ratchet edits (run.go, wait.go).** Counts are unchanged at the ratchet entries 1852 and 2155, which PATTERN-file-length allows. Covered.

**Findings**

1. **MEDIUM — design — `internal/shuttleengine/accountlinks.go:123` (repairGuardedLinks).**
   - On the stop-verb paths, a repair sends no creel mail to the orch, so the report the record asks for reaches only the log.
   - Those paths are the strand broker's end (`internal/strandbroker/handlereffects.go:60`), `lym reed remove`, the orch's remove, dobby, gatefixer, landingshed and others.
   - The repair reports only through `r.notifier`. `SetNotifier` is called only in `internal/loomcli/wiring.go:718`, `internal/battencli/drive.go:558`, `internal/burlercli/wiring.go:155` and `internal/webstercli/wiring.go:215`.
   - The record's Decision asks for "a line in the session's log and a creel mail to the orch naming the session, the link and what stood there".
2. **LOW — consistency — `internal/shuttleengine/run.go:51-55` and `run.go:103-109`.**
   - The `notifier` field doc and the `SetNotifier` doc enumerate every notice the runner sends; they also cover the tenter not-enforced notice.
   - Neither names the new notice of a repaired account link. The doc.go `# Notices` section (doc.go:215-235) does not name it either.
3. **LOW — consistency — `internal/shuttleengine/tenter.go` (`launchWithTenter` doc, about lines 493-516).**
   - The doc lists each error a start returns: a refused start, a writable or redirectable path, a reachable socket.
   - It omits the new refusal while a shared account link does not name its target, which checkSessionStart (tenter.go:528) now returns first.
4. **NIT — consistency — `internal/shuttleengine/doc.go:86-94`.**
   - The new account-link paragraph sits between "The error names each such path and the grants file to change." and "A directory also counts when a directory or regular file at any depth beneath it could be written…".
   - "A directory also counts" now reads as a rule about the guarded links rather than about the guarded paths it qualifies.

Throwaway repositories created: none.

Tool calls:
1. A grep of GuardedPaths across non-shuttleengine code, tests and docs, to find readers and tests of the changed launch and record fields. The manifest held no such search.
2. docs/tenter-network.md account_dir mentions, the Codex GuardedPaths site, `updateRegistry`/`RegisterAccount`, and a manifest search. These checked a doc reader, the other engine, and whether the refusal's way forward works on a registered number.
3. doc.go lines 72-100 and 212-236, Claude mentions in doc.go, and a pattern/ search for redirect. These checked the context of the edited package doc and its Notices section, and any rule document on the guard.
4. A grep of docs and contracts/specs for prose on account links and tents, to find docs left stale by the change.
