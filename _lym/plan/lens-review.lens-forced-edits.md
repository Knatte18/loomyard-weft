```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. I checked what each card's change forces outside the members it names, and whether its glyphs and handle packages are correct.

1. **MEDIUM — card 16, review criterion that no background file names a deleted test.** Card 16 deletes a subtest that a PATTERN background still cites, and no card updates the citation.
   - Card 16 deletes the subtest `TheFourVerbsRefuseFromTheRecordsPrimeAndSeedNothingThere` of `internal/battencli#TestBattenRun_RefusesWhatItMustThenCreatesSeedsRunsLandsAndTearsDownATask`.
   - `pattern/PATTERN-pair-remote.md:205` cites exactly that subtest as the test that "covers" the `RequireDrivableWorktree`-ahead-of-the-name-check rule.
   - Card 16 does not list `pattern/PATTERN-pair-remote.md`.
   - Card 17 lists that file, but its Intent rewrites only "each citation of a test this card deletes". This subtest is card 16's deletion, so after both cards the citation is stale.
   - Fix: add the background to card 16 under `**Extends:**` or `**Edit:**`, pointing it at `taskPairStepNonPrimeRefusal`'s records-prime step. Or widen card 17's wording to every test the change deleted.

2. **MEDIUM — card 1, D1 and "production behaviour does not change".** `nextChaseMove` drops the pause intervals that `chaseStall` reads.
   - The real signature (`internal/dobbyengine/knockoff.go:611`) is `chaseStall(ctx, now, slug, stop knockOffStop, stall *StallState, nudge *NudgeState, posts *[]KnockOffPost, chaseAfter time.Duration, sleeps, paused []pauserecord.Interval)`.
   - The planned head `func nextChaseMove(stall StallState, now time.Time, chaseAfter time.Duration, sleeps []pauserecord.Interval, piecerTakes bool) chaseMove` has no `paused` and no `stop`.
   - Either the pure function cannot reproduce the chase timing over a pause, or the card leaves that part in the method without saying so.
   - Fix: add `paused []pauserecord.Interval`, and the stop facts the decision reads, to the head. Or state in the Intent which of them stay in the method.

3. **MEDIUM — cards 17 and 10, D7's "the other tests in the files that hold them are judged by D6".** The cut cards leave the guard files' other tests out of every cut.
   - Card 17 leaves `wire_seams_test.go` (993 lines) and `driverdeps_test.go` (388 lines) out of its Custom list entirely. Card 10 does the same for `seam_enforcement_test.go`.
   - Only the D7 guard tests in those files are exempt. Their other tests are never put to the redundancy report or D6, which D7 requires.
   - Fix: list those files on cards 10, 17 and 22, keeping the guard tests named as out of the cut.

4. **LOW — cards 7, 14 and 20, `**Move:**` lists.** Each Move list names only part of what its Intent moves.
   - Card 7 also moves, without listing them:
     - the methods other files add to `passHarness`: `tick`, `failingTick`, `state`, `probeAfter`, `listAs`, `tickAt`, `advance`, `restartDobby`, `runNotices`, `minutes`, `tickAfter`;
     - `newLoopClock` and `loopLogCall`;
     - the methods of `knockOffFake` and `stallFake`, plus `failNext`, `chaseKeys` and the other runstall helpers.
   - Card 20 likewise omits the methods of `fakeClock`, `restepHarness`, `lockHarness`, `respawnHarness`, `noticeHarness` and `landFixture`, which its Intent says move "with the methods declared on each".
   - Card 14's Move list is complete for what it names, but none of its Intent's members is a method.
   - A reviewer cannot check the moves against the tree. Name each moved method as a member glyph, or state that every method of a moved type moves with it.

5. **LOW — card 9.** The deleted helper `releaseLoopLockAfterProbeGrace` carries a self-check that the card does not account for.
   - The helper asserts `loopLockHoldTime >= lock.ProbeGrace + 350ms` (`internal/dobbyengine/loop_test.go:729`).
   - `releaseLoopLockAfterHold` and its 100 ms hold drop that check. The card's Intent should say no such floor carries over, since the new waits are injected.
   - Everything the card deletes is accounted for: only the subtests at `loop_test.go:467` and `:522` call the helper. The comments at `:720` and `:724` go with it.

6. **LOW — card 14.** `predrive_test.go` loses `newPreDriveReceiver`, `writeBattenSeed` and `requireNoStatus` to the rig, but its kept tests may still use them.
   - The kept tests are `TestFreshStartCommitsWorktreeCreateThroughTheSeam` (:178), `TestFreshStartSeedCommitFailure` (:220) and `TestBuildShed_TellsTheMachine` (:254).
   - That is harmless within one package, but the card's Intent and ImpactSummary claim "no change to their callers" without naming these callers.

No forced edit was missing for:
- card 6: no reflect or seam-list test enumerates dobbyengine `Deps` fields; `ReexecLockWait` has no reference outside the package but slackengine's own `Deps`; no `//lym:seam` marker names a dobbyengine, battencli or battenshed type these cards touch;
- card 8: neither file has a build-tag header;
- card 15: `bareHub` needs no registration list, since registrations are plain vars (`internal/battencli/flowrig_integration_test.go:45-70`).

I could not confirm the listed glyphs. `lym quarry resolve` ran over them, but my jq filter printed nothing for found and not-found alike, so no `status` was read.

Tool calls:
1. `lym quarry resolve` over the cards' glyphs, filtered by grep: to check the glyph spellings, which my context had only from subagent reports. The output was unreadable.
2. `lym quarry resolve` again with jq, plus a repo grep for the deleted test names: to find stale citations. The jq filter printed nothing.
3. Grep of the three packages' `doc.go` files, the `cmd/` lists and the `//testtiming:keep` markers: to find stated reasons and lists that name the changed tests.
4. The build headers of `stallchain_test.go` and `knockoff_relay_test.go`, `ReexecLockWait` references, the `releaseLoopLock*` callers, `PATTERN-pair-remote.md:203-207`, and whether the Custom-listed files exist: none of these were in my context.
5. The top-level declarations of the five battencli files card 14 edits, `//lym:seam` markers, and the hub registration form: to check emptied files and needed registrations.
6. `lym quarry resolve` of the type names in the planned heads, and the `pauserecord.Interval` uses: to check that the declaration heads match the real inputs. That read showed `chaseStall`'s `paused` parameter.
