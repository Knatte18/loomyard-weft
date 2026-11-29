```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that act on the same state and held each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D3 stamp-time variable × D2 edit-record hook × D4 "one time base": **broken** (F-A)
- D3 stamp variable joining `ScrubbedEnv` × D5 spawn setting it directly: held
- D2 capture step (recording only) × D2 replay running every `settings.json` command per event: held, since the replay settings carry no capture command and D3 bounds the difference
- D2 root comparison leaving out the run directory × D3 recorder reading the run id from that directory's name: held
- D2 root comparison leaving out the run directory × D5 replayed `lym` verbs writing edit records and nudge state there: held
- D2 refusal of a commit during a merge × D6 `conflict-resolved`, which neither stages nor commits: held
- D2 index-change definition × D6 `fixer-fixed` single-parent commit: held, since the index equals HEAD's tree after the commit
- D2 index-change definition × D6 `conflict-resolved`, whose session leaves the merge index as it found it: held
- D2 worktree-write effect × D2 PostToolUse hook replay (`RecordEdit` hashes the file), both shown by one snapshot × D4 effect firing order: **broken** (F-B)
- D6 "every replaying test builds the same fixture" × D7 fix-review rows keeping their own `recordFixerChange` change: **broken** (F-C)
- D6 `fixer-fixed` gate file × D7 culprit fixer row's caps (`FinalizeFixMaxLines` 100, `IsAnyLanguageTestFile`) × the fix review over the same world: **broken** (F-D)
- D7 `FinalizeFixReviewRounds` 1 × D6 `fix-review-rejected`: held; `judgeFixerChange` takes the capped halt at round 1
- D7 model and turn limit taken from the scenario × fixer and fix review sharing `cfg.Fixer` and `cfg.FixerTimeoutMin`: held; no moved row reaches both sessions in one call
- D1 empty world × D7 default deps × D4 cleanup failure on an unanswered call: held; a row expecting no session makes no call
- D1 empty world × D7 `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` counting wrapper: held
- D5 `PATH` with `lym` first × D2 creel Stop command (delivery only when the flag stands): held
- D3 runner input sleeps on the clock × D4 sleeps returning at once: held
- D4 offsets on the replay clock × D7 turn limit from the scenario (deadline is `createdAt + spec.Timeout` on the same clock): held
- D4 "replay out of answers ends" × D4 clock advancing on sleeps: held
- D5 `tier1` replays in the issuing modules × D6 `tier3` recording there × D3 save-time replay check: held
- D7 culprit rows over `fixer-spent`'s always-failing gate × bisection still blaming the leader alone: held
- D7 `failingGate` and `culprit` as package helpers × bisect row keeping `fail.txt`: held
- Constraint (secret refusal) × D3 config-directory placeholder: held
- Constraint (test-isolation exemption) × D5 (test hands the world a `lymbin` path): held
- Constraint (provider-seam scan of production files) × D1 (kit reaches Claude only through `shuttleengines`): held
- Added entry "Order against fabric-core-merge-landing" × `## Open risks`: **broken** (F-E)
- Added entry "Fallback when the tier3 recordings are not made" × Open risks line 1 and the D6/D7 criteria: **broken** (F-F)

**Findings**

F-A — MEDIUM, design, `_lym/discussion/decision-record.md:140`
- **Summary:** D3 says a process whose environment carries the stamp-time variable stamps its events, and that those stamps feed the edit-loop watch. D4 says hook stamps and the runner's clock share one time base. Neither holds for the edit hook.
- **Why:** The replayed edit hook (`lym shuttle hook-edit`) stamps each edit record with `Claude.now`, which is `time.Now`. D3's seam changes only the `date` call in the events recording command. The edit-loop watch then folds those wall-clock stamps against `run.clock.Now()` over its window.
- **Evidence:** `internal/shuttleengine/claudeengine/editrecord.go:69`, `claudeengine.go:71`, `claudeengine.go:79`, `settings.go:478`, `internal/shuttleengine/editloop.go:166`.
- **Fix:** In D3, name `RecordEdit`'s stamp as one the variable also sets, or state as the bound that edit records carry wall-clock stamps. Then also state whether the world's runner sets a notifier (`shuttleengine.Runner.SetNotifier`). Without one, the edit-loop watch never runs in replay.

F-B — MEDIUM, design, `_lym/discussion/decision-record.md:80`
- **Summary:** D2 takes a snapshot at each captured hook invocation. An Edit's worktree write and its PostToolUse hook therefore first show at the same snapshot and share one offset and one following call. Neither D2 nor D4 says which fires first.
- **Why:** The replayed edit hook hashes the edited file as it reads it, and the batching hook reads the transcript for the call it judges. If the hook fires before its write, the edit record holds the old content's hash, or no hash, and the nudge judges a transcript missing the call.
- **Evidence:** `internal/shuttleengine/claudeengine/editrecord.go:63`, `batchingnudge.go:313`, record lines 80–81 and 171–172.
- **Fix:** In D4, state the order: file effects that first show at a hook's snapshot fire before that hook replays.

F-C — LOW, consistency, `_lym/discussion/decision-record.md:229`
- **Summary:** D6 says every replaying test builds the scenario's fixture from the kit. D7's fix-review rows keep their own fixer change (`recordFixerChange` over the run's work commit) in place of `fix-review-rejected`'s change that deletes a test assertion.
- **Evidence:** `internal/loomcli/finalize_queue_integration_test.go:253-261` (`recordFixerChange`), record lines 260–265.
- **Fix:** Either say in D7 that the fix-review rows build the scenario's fixer change, or narrow D6's sentence to the fixtures the moved rows take.

F-D — MEDIUM, design, `_lym/discussion/decision-record.md:218`
- **Summary:** D6 leaves `fixer-fixed`'s gate file and edit unbounded. D7's culprit fixer row lands only if the fixer's change stays inside the row's caps.
- **Why:** `FixCap.Exceeded` sends the change to the fix review when it holds more than `FinalizeFixMaxLines` (100 in the row) lines, or touches a path `IsAnyLanguageTestFile` matches, a `testdata` path or a build-configuration file. The fix review session would then run over a `fixer-fixed` world that holds no fix-review answer, and fail on an unanswered call.
- **Evidence:** `internal/landingshed/fixcap.go:39-67`, `finalize.go:1441-1443`, `finalize_queue_integration_test.go:1842-1848`.
- **Fix:** In D6, bound the fixture. The gate file is a non-test, non-`testdata`, non-build-config path, and the fix stays under the row's line cap, so the row's change is let through without a review.

F-E — MEDIUM, consistency, `_lym/discussion/decision-record.md:355`
- **Summary:** The parent's added entry "Order against fabric-core-merge-landing" asks for `fabric-core-merge-landing` to be named in Open risks. Open risks does not name it.
- **Why:** That run changes `internal/mergeresolve`, `internal/loomcli/landingdeps.go` and `docs/research/no-fake-other-modules.md`, which D6, D7 and D8 build on.
- **Evidence:** record lines 316–320 and 355–364.
- **Fix:** Add the Open risks line the entry asks for.

F-F — MEDIUM, consistency, `_lym/discussion/decision-record.md:357`
- **Summary:** The added entry "Fallback when the tier3 recordings are not made" settles Open risks line 1 ("A declined or failed recording leaves D7 unmet"), so that line should go, as the rubric says for an answered risk. The D6 and D7 criteria ("every recording is committed", the queue file holds no `shedfake.MergeShuttle`) still read as unconditional. Under the fallback, they contradict the entry's landing of the kit without the move.
- **Evidence:** record lines 322–326, 357–358 and 392–397.
- **Fix:** Drop the Open risks line, and make the D6 recording and D7 criteria hold unless the fallback applies, in which case the D7 board note holds instead.

Tool calls:
1. `internal/landingshed/fixcap.go` `FixCap.Exceeded` and `planparser.IsAnyLanguageTestFile`: to know which fixer changes reach the fix review; the manifest held only the call site.
2. grep of `shuttleengine.Runner`'s notifier setter: to judge whether the edit-loop watch runs in a replay world; the manifest showed only `watchEditLoops`' notifier guard.
