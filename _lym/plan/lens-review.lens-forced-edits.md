```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens review of the plan: what each card's change forces outside its listed members.

1. **MEDIUM — Card 12, `reportHeadSHA` needs a re-sign arrow, and its callers are not listed.**
   - Card 12 says `ResetDeps` gains `NoFollow` so that `reportHeadSHA` reads the batch report without following a link. But `reportHeadSHA(geom Geometry, st *State, batch int)` takes no `ResetDeps` (internal/websterengine/reset.go:377).
   - The card lists `internal/websterengine#reportHeadSHA` under Edit with no `->` re-sign arrow, and none of `reportHeadSHA`'s callers in internal/websterengine/reset.go.
   - The report is read through `ParseReport` (reset.go:380), which follows links. No card lists `ParseReport` or a no-follow form of it.

2. **MEDIUM — Card 12, the host saves `state.json` through `SaveState`, which breaks D7's no-follow write rule.**
   - The card says the host saves `state.json` "through `SaveState` into the host-resolved directory". `SaveState` writes through `internal/state` (internal/webstercli/reset.go:175), which follows links. That contradicts D7 and card 7's `writeTentFile` rule for every tent-writable file the host writes.
   - The card also leaves the other webster files the host run reads unlisted: `RunActive`'s `run.lock` and `refuseMidMerge`'s reads (reset.go:142, :153), and `AcquireStateMutation`'s lock under the scratch dir.
   - No `websterengine` save member with no-follow semantics is created.

3. **MEDIUM — Card 7, `writeTentFile` has no file placement and no guard row.**
   - Card 7 creates `writeTentFile`, and card 8's `hostmerge.go` uses it, but the card never names its file.
   - Writing a sibling and renaming it over the target needs an `os.Remove(` of the sibling on a failed write. cmd/lym/destructiveguard_test.go:75-90 bans that token in every `internal/fabricengine` file except `destroy.go` and the files `destructiveGuardAllowlist` lists.
   - The card neither puts `writeTentFile` in `destroy.go` nor adds an allowlist row. Card 7's own claim is that "no later card adds to `destroy.go`".

4. **MEDIUM — Card 7, the new recording executors in `destructiveGuardRecordingExecutors` are not named.**
   - The card says only "rows added to `destructiveGuardRecordingExecutors`" (cmd/lym/destructiveguard_test.go:159).
   - The rows go unnamed, and so do their exact `declPrefix` strings: `moveOwnRef`, `resetIndexAndWorktree`, `removeMergeState`, `writeDetachedHead`, `replaceIndex`, `removeStageDir` and `pushOwnBranchLeased`.
   - `releaseIndexLock` and `SweepHostStageDirs` take no `rec`, yet the card puts both among the destructive primitives in `destroy.go`. It doesn't say whether they are exempt from the leading-`rec` rule or should take `rec`.

5. **LOW — Card 9 creates a test-fake method without declaring it.**
   - The new `Broker` method `StartKindWith` must be implemented on `fakeBroker` (internal/shuttleengine/brokered_test.go:56).
   - The card lists `internal/shuttleengine#fakeBroker` under Edit but declares no `plan:internal/shuttleengine#fakeBroker.StartKindWith` Create handle, though every new member a card creates needs one.
   - The search for `) StartKind(` found only `fakeBroker` and `strandbroker.Client`, so no other implementer is missed.

6. **LOW — Card 8 changes `readConcludeAnswer` and `readRecordedMergeAnswer` without re-sign arrows.**
   - Card 8 changes both to answer from the own ref's tip and an admin-dir file read in host mode.
   - Both take `(reader, dir, ask, facts)` and are called with `m.f.warpPath` (internal/fabricengine/mergelifecycle.go:48, merge.go:326, :372, :378, :384). Neither can reach `f.own` or `f.host`.
   - So each needs a re-sign arrow with a `*Fabric` or own-branch parameter, and its callers in `mergeRun.readConclude`, `readRecorded`, `readLanded` and `readRecordsLanded` need listing. None are listed.

7. **LOW — Cards 7, 10 and 12 change each entry's overview line but leave the background file's opening line as it is.**
   - Each background file opens with the overview rule text (pattern/PATTERN-lym-files.md:3).
   - Card 7 only extends `pattern/PATTERN-lym-files.md`, and Extends cannot rewrite its opening line. Card 10 rewrites one bullet of `pattern/PATTERN-strand-broker.md`, and card 12 one section of `pattern/PATTERN-tent-exits.md`.
   - Each background's opening line would go stale. Card 7's background target should move to Edit, and all three should name the opening-line rewrite.
   - I found no test in `internal/pattern` that pins the opening line, so the gate does not catch this.

8. **LOW — Card 14 rewrites `merge-in`'s help text without checking tests that may pin it.**
   - The card rewrites `merge-in`'s `Long` help ("a tented merge-in merges the parent branch whatever it names").
   - `internal/fabriccli/help_test.go` and `argsarity_test.go` may pin the help or the argument count. The card lists neither and names no grep for the old text, as the reworded-message rule requires.

9. **LOW — Card 15 is limited to one of the beam's `ReadParentTips` calls, and the card doesn't say the others stay outside the tent.**
   - The other `deps.go` calls pass `false` (internal/beamcli/deps.go:181, :207), so they need nothing.
   - `ReadParentTips` callers in `loomcli` (`subjects.go:244`, `landingparentpush.go:27`, `landingdeps.go:568`) and `landingshed` are not addressed.
   - D10 names only `ready` and `merge-parent`, so this holds only if those callers never run inside a tent. The card should state that.

10. **LOW — Card 10's imports are unverified for a cycle.**
    - Card 10 has `internal/strandbroker` import `internal/darnengine` and `internal/websterengine`. It claims "neither of which imports strandbroker" from direct imports alone; my search confirmed no direct import.
    - A transitive import through `creelengine` or `shuttleengine` is not checked. Importing all of `websterengine` for one role constant also weighs on a package whose doc says its rules decide from plain facts.

Tool calls beyond my context:
- Two `lym quarry resolve` runs over the glyphs the cards list. I had not resolved them.
- A grep for `StartKind` implementers, `strandbroker` imports and `destructiveguard_test.go`'s tables. I had not searched for the `Broker` implementers, import edges or the guard tables.
- A read of `destructiveguard_test.go`'s banned tokens, allowlist and recording-executor table. I had not seen the guard's token list or scope.
- A read of `beamcli/deps.go:175-215`, `internal/pattern/check.go` and the pattern background openings. I lacked the other `ReadParentTips` calls and how background files open.
- A grep of `internal/pattern` for a background-versus-overview check. I needed to know whether the stale opening lines are machine-checked.
