```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (F1, F2, F3, F7).

One finding, no blocking ones.

**LOW — `internal/tendercli/deps.go`, `PushPair` and `PushPrimeRecords` narrowed branches.**
- The narrowed branches return `nil` without spawning.
- `recordSpawn` (`internal/tenderengine/resume.go:328-334`) appends `name` to `report.Spawned` whenever the error is nil.
- From a narrowed session, a resume report therefore lists `pair:<other slug>` and `prime-records` as spawned although no pusher started.
- The report is output only. I found no caller that acts on `Spawned`, so the behaviour stays correct. A reader of the report is misled.

I found no wrong result in the rest:
- **F1:** a narrowed session with an unparseable strand name has an empty `own`, so every slug differs and nothing spawns. The review documents that outcome.
- **F2:** the new assertion fails with the `RefuseHubDaemonFromNarrowedSession` call removed from `RefuseSpawnOutsideArea`, per the fixer's red-check.
- **F3:** the new checks sit before any token or config write, and `refuse` is defined before both. `startFarmListener` keeps its own check for the gate call's path.
- **F7:** `readRecord` returns the sentinel itself, so `errors.Is` matches. The ordinary error path is unchanged.

Calls made:
1. `grep PushPair|PushPrimeRecords` in `internal/tenderengine`: to find the callers of the changed closures. My context lacked `tenderengine`.
2. `grep -A14 "^func recordSpawn"`: to see how a nil return is reported. My context lacked it.

No throwaway repositories were created.
