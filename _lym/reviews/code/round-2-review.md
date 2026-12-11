---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/rundir.go#findRunningRunByStrandName
    summary: "The arbiter's ruling arbiter-r1-07d47a, like the Goal, has a code run reach its session's run record through the live strand's GUID and FindRun/findRunByStrand, match an opened session's strand.json by that GUID, and drop the newest-running-record pick by name. HEAD still matches LYM_STRAND_NAME against running run.json records, newest CreatedAt winning (findRunningRunByStrandName), and matches opened sessions by StrandName (codeRunTentAccount in internal/shuttleengine/tentaccount.go). So a run.json that a crashed driver left at running under a reused role name such as ly:explore still hands a code run the dead run's account. This happens whenever the live session under that name is an opened session, which has no run.json, or is a run whose record is older."
    fix: "Implement the ruling. In internal/shuttleengine/tentaccount.go#codeRunTentAccount, resolve strandName to a GUID first: load reed's state with reedengine.LoadState(filepath.Join(anchorPath, lymdirs.DotLymDirName)). shuttleengine already imports reedengine in open.go. LoadState returns nil for an absent file. Find the entry of its Strands whose Name equals strandName and take its GUID. With no state or no such strand, return reader.NextTentAccount(). An unreadable state is an error naming the way forward. Then reuse revivalTentAccount's lookup with that GUID: findRunByStrand(root, guid), falling back to openedTentAccount with a match on record.StrandGUID == guid. Drop the ended check, since the GUID identifies the live strand. Delete findRunningRunByStrandName from internal/shuttleengine/rundir.go once nothing calls it. Update the doc comments that describe the name lookup: codeRunTentAccount's, CodeRunConfinement's in internal/shuttleengine/tenter.go, and the paragraph in internal/shuttleengine/doc.go ('A code run runs on the account of its session's running run'). In TestTentAccount (internal/shuttleengine/tenter_test.go), add the row the ruling asks for. The codeRunTentAccount call there will need the reed state written under the test's anchor: a newer record under the same strand name at Outcome running and another GUID, plus the live strand's own record, with the live strand's account the one expected. Also change the opened-session code-run row to match by GUID. Unverified: whether a code run inside tenter can read <anchor>/.lym/reed.json, which the decision record's open risk names as unread. I did not read the _tenter policy's grants."
prior:
  - id: F1
    status: resolved
    answer: "Runner.Open writes strand.json (GUID, name, CreatedAt) into the session directory after AddStrand. revivalTentAccount falls back to findOpenSession matched by GUID and resolves through LaunchedTentAccount(sessionDir), where Claude's OpenLaunch writes account.json. launchWithTenter is passed the same sessionDir, so the account_dir grant and the line's CLAUDE_CONFIG_DIR come from one record. TestTentAccount has rows for the revival of an opened session, for one that recorded no account, and for a code run from an opened session. The code run's match by name is carried under F2's carry."
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "NextTentAccount calls launchConfigDir(false). That skips refreshStaleReadings, and unboundAccount(false) uses judgeStoredAccounts. pickRow already judged stored readings only. No usage request is sent. accountUsage can still merge a per-hub reading into a machine-wide record once per account (takeHubReading), with no request; every stored judgment did that before this diff."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

### [MEDIUM] A code run still finds its session's account by strand name, not by the live strand's GUID

**Location:** `internal/shuttleengine/rundir.go#findRunningRunByStrandName`, with its caller `internal/shuttleengine/tentaccount.go#codeRunTentAccount`.

**Issue:** The decision record's ruling `arbiter-r1-07d47a` settled round 1's F2 as choice (a): resolve `LYM_STRAND_NAME` to the live strand's GUID through `reedengine.LoadState`, look the run up by GUID, match an opened session's `strand.json` by GUID, and drop the newest-running-record pick by name.
None of the round-1 fix commits (`39912c3`, `01e77e1`, `da48b90`, `881b0ee`, `e129b57`) names F2, and the code at HEAD is unchanged on this point.
`findRunningRunByStrandName` picks the newest `run.json` at `running` whose `StrandName` matches.
The opened-session fallback matches `StrandName` among sessions without an exit marker.
Reed reuses role names, and a driver that crashed leaves its record at `running`.
So a code run from an opened session under the same name, which has no `run.json` of its own, takes the dead run's account.
The same happens for a live run whose record is older than the stale one.
The account_dir grant and `CLAUDE_CONFIG_DIR` then name that account, not the one the session runs on.
The row the ruling asks for, a stale running record under the same name that is not chosen, is absent from `TestTentAccount`.

## Focus notes

- Focus 1 (opened sessions): settled as resolved, see the `prior` entry for F1.
  An opened session's `strand.json` is written only after `AddStrand` returns, so a code run in the moment between the pane's start and that write takes the fresh-launch account.
  The new GUID lookup has the same window.
  It is not raised: this is an incremental round, and the window is too small to meet the bar for a new BLOCKING finding.
- Focus 2 (code-run lookup): the code does not follow the Goal, and the ruling that settles it is not implemented; a stale running record can still hand a code run a dead run's account. Carried as F1 above.
- Focus 3 (`launchConfigDir`): `NextTentAccount` sends no usage request. Its one write is the existing one-time merge of a per-hub reading; see the `prior` entry for F5.
