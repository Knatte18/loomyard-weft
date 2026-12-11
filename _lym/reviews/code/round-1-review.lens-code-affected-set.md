```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads or asserts it and check whether the diff left any of it wrong.

**Per change, the set found, covered or not**

1. **`pushledger.Update` loses `now`.**
   - Production callers: `battencli` (land, wire), `beamcli/dobbydeps`, `boardengine/sync`, `loomcli` (prepush, pusher), `pairteardown/landingstands` and `runpusher` (parent, parentseams, run, start, targetreads). All are updated.
   - Test callers in those packages and in `dobbyengine`, `fabriccli` and `pushledger`: all updated. A grep turned up no call still passing a time.
   - Covered.
2. **`runpusher.RecordLanding` and `runpusher.PruneLedger` lose their time argument.**
   - Callers: `fabriccli/anchordeps.go:653`, `loomcli/landingdeps.go`, `beamcli/dobbydeps.go:404`, and the tests `loomcli` (aheadawait, landlocally, parentpush) and `runpusher/start_test`.
   - Covered.
3. **`pushledger.LastClear` and the `clear.json` write are removed.**
   - No Go reader is left.
   - `pushledger/doc.go`, the header of `ledger.go`, the `timeRecord` comment and `fabriccli/syncstatus.go` are updated.
   - `internal/lymdirs/dirs.go:100` is not updated: it still describes the ledger directory as holding the clear time. **Not covered** (finding 1).
   - `docs/research/sonnet-fan-bench/...` mentions `clear.json`, but those are dated study reports, not current docs. Covered.
   - Pattern files: `PATTERN-lym-files.md:28` and `PATTERN-pair-remote.md:38` mention the push ledger but not the clear time. Covered.
   - No stencil or spec mentions it.
4. **The meaning of `Entry.FirstOwed` changes: a landed push now moves it forward.**
   - Readers: `SyncStatus` (updated); `runpusher` `nextDue`, `markOwed` and the start path (same values for every existing case); `boardengine.settleOwedPush`, which compares against the value it read before, so it still works.
   - `dobbyengine/pushsummary.go:225-231` `owedSince` is not updated: its doc and logic still treat `FirstOwed` as when the push became owed, and use it in place of older landings. **Not covered** (finding 2).
   - Tests asserting "owed since" lines in `dobbyengine/pushsummary_test.go` seed `FirstOwed` directly, so they are unaffected.
5. **`SyncStatus` now counts minutes from the oldest owed work instead of the clear time.**
   - `fabriccli/pushsyncstatus_integration_test.go:68-81` seeds `FirstOwed: time.Now()` and expects `0m`, which still holds.
   - `reedcli/barpush_test.go:64` uses a fake sync function.
   - Docs that describe the field (`docs/overview.md:727`, `reedcli/doc.go:13`, `reedengine/barstate.go`) don't describe how it is computed.
   - `boardengine/doc.go:501` ("sync age counts only what is still unpushed") is still true.
   - Covered.
6. **Entry reads skip a leftover `clear.json`.** `TestEmptyHub_ReadsAsAnEmptyLedger` covers it.
7. **Rubric checks for this lens:**
   - Declared PATTERN changes: the directive declares none.
   - Commit messages and departures: the one commit carries `Root-Cause:` and no `Pattern-Departure:` or `Loosened-Check:` trailer.
   - Stencil wording: no stencil is touched.

**Findings**

1. **LOW, consistency, `internal/lymdirs/dirs.go:100`.** The `PushLedgerDirName` doc still says the directory holds "the time the hub last had nothing owed". The diff stopped writing that file and no code reads it. Evidence: `internal/lymdirs/dirs.go:99-101` against the `clearFileName` and `LastClear` removal in `internal/pushledger/ledger.go`.
2. **MEDIUM, consistency, `internal/dobbyengine/pushsummary.go:225-231` (`owedSince`).**
   - The function still documents `FirstOwed` as "when the entry's push became owed" and falls back to the oldest landing only when `FirstOwed` is zero.
   - Now that a landed push moves `FirstOwed` to the attempt time, an entry whose landings outlast a landed push gets an "owed since" line dated after those landings. `SyncStatus` takes the earlier of the two. The summary line and the sync field then report different ages for the same entry.
   - Evidence: `pushsummary.go:225-231`; `pushledger/syncstatus.go` (diff lines 357-360, the min over landings); `runpusher/run.go` `pushUntilLevel`'s `onMark` branch, which shows a landed push of the landing key can leave its landings standing; and `ledger.go:52`, the new `FirstOwed` doc.

**Tool calls**
- Grep of `PATTERN.md`, `pattern/`, stencils and specs for clear-time and ledger wording, plus the remaining callers of `Update`, `RecordLanding` and `PruneLedger`: my context had no rule-doc search and no full caller list.
- Grep of the sync-field and owed-since assertions in the `fabriccli`, `reedcli`, `boardtest` and `dobbyengine` tests: my context held the test diffs but not these assertion lines.

I created no throwaway repositories.
