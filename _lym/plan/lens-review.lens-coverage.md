```yaml
lens: coverage
outcome: reported
```

Coverage-lens review of the farm-release-swap plan (eight cards).

**Findings**

1. **BLOCKING** — PATTERN changes / card 8: the plan cannot pass its own gate. The overview's Shared Decisions ("Open conflict: PATTERN.md headroom") states the verbatim `PATTERN-lym-release` line takes `PATTERN.md` past `pattern.HeadroomBytes` (15564 = 95% of `MaxOverviewBytes`, `internal/pattern/check.go:19`), yet card 8 still prescribes that line with no way out, so `pattern-headroom` / `pattern-card-headroom` refuse it. A parent-recorded `changes` entry or a shorter `adds` text is needed before the plan can pass.

2. **MEDIUM** — D4 (start script, installed release fails its probe with no previous server) / card 6: the planned route cannot reach the record's outcome and no test drives it. D4: the script records the failed release as refused and drops it *first*, then treats the farm as holding no release, skipping a refused build, and stops naming a newer signed deploy when the starting hub's build is the refused one. Card 6 instead writes the refusal through the fetched hub build "once its probe passes". In the common case the hub's build *is* the failed release's `lym`, so nothing is recorded before the fetch, the script fetches the same failing build, its probe fails, nothing records the refusal, the stored release stays, and every later start loops through the same branch; the record's "starting hub's build is the refused one" stop is never reached. None of `TestStartScript`'s three new subtests covers the `unrecorded` route. Proposed change: run the refuse mode with the installed binary that failed its probe (a failed probe does not stop a separate mode from running), fetch only after, and add a subtest for this route.

3. **MEDIUM** — Acceptance criterion 2 / card 5: the broad test omits "a start of the farm by a listener without a release" changing nothing on the farm or the receiver. Step 4 of `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` only *connects* a listener without a release; it never runs the start script against a farm holding R1, which the criterion asks for in the same test. D5's "start script runs the installed release and fetches nothing" is only tested in isolation (`TestStartScript`'s `AFarmHoldingAReleaseRunsItsInstalledServerAndFetchesNothing`, card 6).

4. **MEDIUM** — D5 old-frames migration (farm side) / card 4: no planned test reaches the migration store branch (a pushed verified release whose `LymSHA256` equals the farm's build id is stored, a non-release `lymfarm.previous` removed, the connection closed). Card 2's first test row covers only the listener sending old frames to a fake old farm. This branch is the one-way move onto this build; a break leaves the farm without a pin or release, or cycling connections.

5. **MEDIUM** — D4 "checks each hash" / card 4: no row reaches a push whose plugin tar does not hash to `PluginTreeHash`. Without it the farm stores and offers a corrupt release record, and every receiver's `extractCheckedPlugin` then fails at every offer, which corrupts a record and so guards something critical. `TestACallerOfAnotherBuildIsGrantedNoRun`'s new rows cover key, serial, refused serial and no pin, not the tar.

6. **MEDIUM** — D4 `--repin` refuses in a tent / card 7: no test reaches the CLI refusal `runFarmStart` makes through `hubgeom.RefuseHubDaemonInTent("farm repin", …)` while a listener is live; `TestSocket_TentedPeer`'s new row covers only the listener's socket check. The CLI guard protects the farm's trust root, and the record states it holds "whether or not a listener is live".

7. **LOW** — Criterion 2 step 3 / card 5: the second receiver's setup does not reach the install it claims unless its installed-plugins record names the plugin (`RecordPlugin`) and it holds the pin; without the record entry `lymrelease.Holds` counts the plugin as matching and `Decide` returns `DecisionCurrent`, so nothing is installed and the release-directory assertion fails. Step 3 names neither the record entry nor the pin.

8. **LOW** — D4 / card 3: `restorePrevious`'s new branch (swapped start with a stored release and no previous binary records the refusal and drops the release) has no test of its own. The `RefuseStoredRelease` rows reach the helper, but `TestRestorePreviousWithNoPreviousBinaryRestoresNothing` keeps a setup with no stored release, so the wiring in `restorePrevious` is unreached.

9. **LOW** — D5 down reason "which side lacks a verified release" / card 2: no row covers the farm-runs-no-release side (`ReleaseRunning` 0); rows cover only this machine holding none and the dev build.

10. **LOW** — D4 "Any linked machine … carries a release on to a farm that lost it": no planned step has a receiver push to a farm; card 2's push rule permits it, but every push in the broad test comes from the signer.

**Coverage map**

| Requirement | Card | Test |
|---|---|---|
| D4 pin from first listener | 3 | `TestFarmReleaseRecords`; broad step 1 |
| D4 key mismatch refusal | 2, 3 | card 2 "Another pin" row; card 3 row 2; broad step 4 |
| D4 `--repin` CLI | 7 | socket rows only (finding 6) |
| D4 repin keep/drop | 3 | `TestFarmReleaseRecords` rows 3–4; broad step 6 |
| D4 serial report and push | 2 | `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` |
| D4 refused serial not pushed | 2 | card 2 row; broad step 5 |
| D4 verify, pending, swap | 4 | `TestUpdate`; broad step 1 |
| D4 Hello serials | 3 | `TestFarmReleaseRecords` row 8 |
| D4 offer and fetch | 5 | broad steps 2–3 |
| D4 probe failure refused | 4 | broad step 5; `TestUpdate` |
| D4 previous-binary rules | 3, 4 | `TestUpdate` subtests; `TestFarmReleaseRecords` row 7 |
| D4 start-script fallbacks | 6 | partial (finding 2) |
| D5 listener no longer sends its `lym` | 2 | criterion 1 subtest |
| D5 farm refuses old updates | 4 | `TestACallerOfAnotherBuildIsGrantedNoRun` rows |
| D5 start script keeps a release | 6 | `TestStartScript` |
| D5 migration | 2, 4 | listener side only (finding 4) |
| D5 dev build | 2 | card 2 row |
| D8 glossary | 8 | review |
| Criterion 1 | 2 | `TestUpdate/AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` |
| Criterion 2 | 5 | broad test (gaps: findings 3, 7) |
| Criterion 3 | 8 | review |
| Criterion 4 | 8 | review |

No further tool calls were made.
