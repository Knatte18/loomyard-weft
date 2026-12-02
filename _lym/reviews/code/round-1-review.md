---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/claudeengine.go:297
    summary: "The status line's kind is the strand's role segment (`darn`, `<prefix>-<seat>`), not the row name D7 asks for, and the docs, flag help and change description claim it is the row name."
    fix: "Carry the row name of a run's producer, perch or fixer to the launch and pass it as the kind. Add a field to `shuttleengine.Spec` (in internal/shuttleengine/spec.go) holding the recipe row name, set it where a shed row spawns its producer, perch or fixer, and have `sessionKind` (internal/shuttleengine/claudeengine/statusline.go) return it first, then `orch` for an orch, then the role. Unverified: where the shed driver holds the row's name at the point it builds the spawn spec; `seatengine.buildSpec` (internal/seatengine/prompt.go:248-266) has only `table.RolePrefix`, `table.Segment` and `seat.Name`, so the field must be filled by the caller that knows the row. Keep the docs that say `a run's row name` (accountkeeper.go `StatusLineCall.Kind`, claudeengine/doc.go, sessionledger.go `ledgerEntry.Kind`, the `--kind` flag help in internal/claudecli/cli.go, docs/reference/claude-accounts.md) true to the code, and correct the change description's `kind` bullet in _lym/landing/summary.md, which claims the spec's role is a run's row name."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountstore.go:111
    summary: "`readUsage` is now called only from accountstore_test.go, so a production file holds a test-only function, against PATTERN-test-only-code."
    fix: "Delete `readUsage` from accountstore.go. Rewrite the three uses in internal/shuttleengine/claudeengine/accountstore_test.go (lines 59, 80, 105) to read the record with `readCacheRecord[usageRecord](usageFilePath(dir, \"1\"))`, or move `readUsage` into that _test.go file if the table reads several accounts."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/claudeengine.go#Claude
    summary: "The `hubAccountDirs` seam lets machineusage_test.go hand-write the hub list that `hubregistry` produces in production, a stand-in for another module's state that PATTERN-test-stand-ins forbids; `recordedHubAccountDirs` is never driven."
    fix: "Remove the `hubAccountDirs` field from `Claude` and the branch in `knownHubAccountDirs` that reads it. In machineusage_test.go, subtests `ABlockStillAheadInAnyHubsPerHubRecordReadsAsABlock` and `TheFirstReadTakesTheNewestPerHubReadingOnce`, build two hubs with `hubforge`, record them in the engine's `stateDir` through `hubregistry.Open(stateDir)` and `Records.Record`, and seed the per-hub records at `fabriclayout.ClaudeAccountsDir(hubPath)`. Unverified: that `Records.Live` admits a hubforge hub outside an area, which needs the hub's Bolt record to read the recorded shortname (hubregistry.go:243-249); if hubforge cannot give that at tier0, the test moves to the lowest tier that can build such a hub."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/sessionledger.go:363
    summary: "D7 names D8's minimum active time as a named constant in `claudeengine` beside the span, spacing and pruning age, and the diff leaves it out."
    fix: "Add a named constant for D8's minimum active time, 15 minutes per the record's auto-mode assumption, to the const block in sessionledger.go beside `activeSpan`, `sampleSpacing` and `ledgerPruneAge`, with a doc comment saying what it bounds. Drop the change description's design-decision bullet that says D8's minimum active time is not added."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/command_test.go:752
    summary: "`checkOpenCreelFiles` loosened an exact equality on the status line command to a prefix and suffix check that admits any kind and model, with no `Loosened-Check:` trailer."
    fix: "Restore an exact comparison: build the wanted command as `wantStatusLine + \" --kind '<kind>' --model '<model>' --launch '\" + launch.SessionID + \"'\"` with the kind and model the open launch's spec gives (`sessionKind(spec.Role, \"\")` and `modelKey(spec.Model)` evaluated by hand into literals for the test's spec), and compare with `!=`. Unverified: that the test still fails once the open launch's kind or model is broken."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountmigrate_test.go:127
    summary: "The check that account 2 gets no record seeded from the retired one went from `reflect.DeepEqual(seeded, usageRecord{})` to windows and block alone, with no `Loosened-Check:` trailer."
    fix: "Compare the whole record again with `reflect.DeepEqual` against the exact record the migration leaves, `usageRecord{}` or `usageRecord{HubReadingTaken: true}` when the run reads usage through `accountUsage`. Unverified: which of the two the migration path leaves, and that the test still fails once the migration seeds account 2 from the retired record."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch
    summary: "A sample's time and windows are taken before the ledger lock, so two concurrent calls can append an older, lower sample after a newer one, breaking the log's oldest-first order."
    fix: "In `recordLaunch`, under the ledger lock, read the account's usage record from `usageFilePath(dir, entry.Account)` and take the sample's windows from it, instead of the `windows` argument read in `RecordStatusLine`. In `appendSample`, append nothing when the log's last sample's `At` is after `sample.At`."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch
    summary: "Another launch's call prunes an entry whose last activity is the zero time, such as a run whose stamp has not been touched yet, though D7 prunes only entries older than 24 hours."
    fix: "Add a `StampedAt time.Time` field (`json:\"stamped_at,omitzero\"`) to `ledgerEntry`, set it to `now` on every `recordLaunch`, and prune an entry only when the later of its `LastActivity` and `StampedAt` lies more than `ledgerPruneAge` before now."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriclayout/hubpaths.go:109
    summary: "The `ClaudeAccountsDir` doc still says the directory holds the usage records, which now live machine-wide."
    fix: "Reword the doc of `ClaudeAccountsDir` to say it holds the Claude account file and the per-hub usage records an older build wrote, matching `lymdirs.ClaudeAccountsDirName`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/sessionledger_test.go:677
    summary: "`ACallWithoutALaunchRecordsTheReadingAlone` and `ADefaultCallRecordsNothingAndSucceeds` repeat cases `TestClaude_RecordStatusLine` in accountverbs_test.go already holds, adding only a no-ledger check."
    fix: "Drop the two subtests and add to `TestClaude_RecordStatusLine`'s table a check, on every row, that its call (which names no launch) leaves no session ledger at `ledgerPath(usageDir)` and no sample log at `samplePath(usageDir, tt.account)`."
  - id: F11
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/command.go:505
    summary: "An opened session with no hub board directory writes no settings and so gets no status line, though D7 asks for it on every launch lym builds."
    fix: "site not found — In `OpenLaunch`, when no hub board directory is told, still give the session lym's status line, by writing a settings file holding only the `statusLine` entry under `dir` and passing it with `--settings`, or by passing the settings JSON inline as `operatorStatusLineArgs` does. Unverified: whether the open launch with no board directory may create files under `dir`, which its doc says it does not."
  - id: F12
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shuttleengine/claudeengine/statusline.go:33
    summary: "`statusLineRefreshSeconds` is a package `var`, though D7 names the sample spacing a named constant and its value is a constant expression."
    fix: "Declare it `const statusLineRefreshSeconds = int(sampleSpacing / time.Second)`."
  - id: F13
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountregistry.go:318
    summary: "An operator whose own arguments carry `--settings` hands claude two `--settings` flags, and which one wins is unchecked, so the status line may be lost silently."
    fix: "In `operatorStatusLineArgs`, when args already hold `--settings` or `--settings=`, log at Warn that the operator's settings may replace lym's status line. Unverified: how Claude Code treats a repeated `--settings`."
---

### [BLOCKING] The status line's kind is the strand role, not the row name

**Location:** `internal/shuttleengine/claudeengine/claudeengine.go:297`

**Issue:** D7 sets `kind` to the row name for a run's producer, perch or fixer.
`Prepare` passes `sessionKind(spec.Role, spec.ConfigRole)`.
`spec.Role` is the strand's role segment, built by `seatengine.SeatRole` as `prefix-seat`, such as `darn` from `darnengine`'s `darnRole`.
`shuttleengine.Spec` carries no row name, so a Darn-Write producer records `darn` rather than `Darn-Write`.
The forecast that reads the ledger by kind gets the wrong groups.
The docs, the `--kind` flag help and the change description all say the kind is the row name.

### [BLOCKING] `readUsage` is left reachable only from tests

**Location:** `internal/shuttleengine/claudeengine/accountstore.go:111`

**Issue:** Every production caller now uses `accountUsage`, and the only remaining callers are in `accountstore_test.go`.
PATTERN-test-only-code bars a function only tests call from a production file.

### [BLOCKING] The hub list is a hand-written stand-in for `hubregistry`

**Location:** `internal/shuttleengine/claudeengine/claudeengine.go#Claude`

**Issue:** In production, `hubregistry.Live` fills the `hubAccountDirs` seam.
The two D6 subtests in `machineusage_test.go` fill it with a literal list instead.
That is a function in a seam field simulating another module's records, which PATTERN-test-stand-ins forbids.
`recordedHubAccountDirs` is never driven, so a wrong path from the hub record to the account directory would drop the one-time take and the per-hub blocks with no test failing.

### [MEDIUM] D8's minimum active time is not a named constant

**Location:** `internal/shuttleengine/claudeengine/sessionledger.go:363`

**Issue:** D7 names four constants and the Goal delivers "the named constants".
The diff declares three of them.
The change description gives the omission as the writer's own design decision, and the record holds no added entry for it.

### [MEDIUM] An exact status line assertion was loosened without a trailer

**Location:** `internal/shuttleengine/claudeengine/command_test.go:752`

**Issue:** At the review base `checkOpenCreelFiles` compared the command for equality.
It now checks only a prefix and a suffix, which admits any kind and any model.
No commit in the range carries a `Loosened-Check:` trailer.

### [LOW] The migration test's no-seed check was loosened without a trailer

**Location:** `internal/shuttleengine/claudeengine/accountmigrate_test.go:127`

**Issue:** The whole-record `DeepEqual` became a check of windows and block alone, so any other field now passes.
No trailer names the loosening.

### [LOW] Concurrent status line calls can append samples out of order

**Location:** `internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch`

**Issue:** `RecordStatusLine` takes `now` and re-reads the windows before `recordLaunch` takes the ledger lock.
Suppose a later call appends first.
The earlier call then appends an older sample with a lower percentage, so the log is no longer oldest first and the forecast would read a falling rate.

### [LOW] A launch with no activity yet is pruned at once

**Location:** `internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch`

**Issue:** `now.Sub(time.Time{})` exceeds `ledgerPruneAge`, so any other launch's call drops an entry whose stamp has not been touched yet.
D7 prunes only entries older than 24 hours.

### [LOW] `ClaudeAccountsDir`'s doc is stale

**Location:** `internal/fabriclayout/hubpaths.go:109`

**Issue:** The doc still says the hub's directory holds the usage records.
The diff updated `lymdirs.ClaudeAccountsDirName` to say only an older build's per-hub records stay there.

### [LOW] Two new subtests repeat an existing table's cases

**Location:** `internal/shuttleengine/claudeengine/sessionledger_test.go:677`

**Issue:** `TestClaude_RecordStatusLine` already calls without a launch and on `default`.
The new subtests add only the absence of a ledger, which that table can assert on every row.

### [LOW] An opened session without a board directory gets no status line

**Location:** `internal/shuttleengine/claudeengine/command.go:505`

**Issue:** D7 covers every launch lym builds.
`OpenLaunch` still writes no settings when no hub board directory is told, so that session records no usage or ledger entry.
The change description states the gap, but no added entry licenses it.

### [NIT] The refresh interval is a variable

**Location:** `internal/shuttleengine/claudeengine/statusline.go:33`

**Issue:** The value is a constant expression, and D7 asks for the spacing as a named constant.

### [NIT] A second `--settings` from the operator can shadow lym's

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go:318`

**Issue:** `OperatorLaunch` puts lym's `--settings` ahead of the operator's arguments.
Two `--settings` flags reach claude, and which one it keeps is unchecked.

## Rejected

- code-tests F3 (no test for the operator's status line arguments): losing the operator's status line costs readings but lands no wrong code and corrupts no record. The rubric makes a missing test for such a case no finding.
- code-scope F3 (the told worktree's own account directory is added to the hub list): that directory belongs to a hub of this machine, so the set D6 names is unchanged in every case but a hub missing from the record. Covering that hub is within D6's intent, and the change description states it.
- code-correctness F3 (a corrupt hub record now fails every pick): the hub record is lym's own Go-written state, and its refusal names the unreadable file. Failing loud on it follows the repository's error rule and is no defect.
