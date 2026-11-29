```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fixes cover every member of each set-premise finding.

**Findings left unchecked:** none.
- Set-premise findings checked: F1, F2, F5, F6, F9 and F11.
- F1, F2, F6 and F11 cover every member.
- F5 has no other site in `contracts` that says a paused run is never resumed.

**Findings**

1. **LOW**: F9, `internal/tenderengine/bolthold.go`, the `BoltHoldRequest.HoldsParentLock` doc.
   - The doc still says "A slug that does gets no entry and has its bolt-hold entry lifted".
   - An entry carrying a hold reason is not lifted there. `case hasOwn && own.Caller == pauserecord.BoltHoldCaller && own.HoldReason != ""` also catches the lock-holding slug and rewrites it into a `dobby` hold.
   - The fixer updated the `Standing` field comment just above it but not this one.

2. **LOW**: F9, `internal/adoptcli/holdcheck.go`.
   - The fixer added the hold-reason exception only to the `dropBoltHoldEntries` doc.
   - Its siblings still say every bolt-hold entry is lifted:
     - the `DropBoltHold` field doc: "DropBoltHold lifts this machine's bolt-hold entries from the pause record";
     - the doc near line 119: "lifts the bolt-hold entries";
     - the `dropBoltHoldEntriesOnce` doc: "lifts the bolt-hold entries the record at recordPath holds now".
   - The failure line near line 224 ("the worktree's dobby lifts them at its next tick") has the same gap.

**Outside my sets:** `internal/pairteardown/skip.go:230` (`runLockRefusal`) still says "`lym tender resume` with no slug, which lifts every live entry of the hub". The change under review makes a resume with no slug leave hold entries standing. No review finding names this text and the fixer did not touch it.

**Tool calls**
1. Grep for texts about lifting bolt-hold entries across `internal`, `contracts`, `docs` and `tools`: my context held only part of these sites.
2. Grep for texts saying a paused or halted run is not resumed: my context held only the `orch-role.md` and `dobbyengine/doc.go` spans.
3. Grep for readers of the hold fields, to find other renderers for F1 and other sites for F9: my context had not searched them all.
4. Read of the spans in `battenshed/innerrun_pause.go` and `pairteardown/skip.go` that render pause text: neither file was in my context. `pauseHoldReason` names no resume, so it needs no F1 reorder.
