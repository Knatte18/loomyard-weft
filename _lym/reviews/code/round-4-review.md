---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "d16b375 deletes both-windows.json and its source.yaml entry; the one recording left, five-hour-not-started.json, is marked rebuilt false with a live source, and TestParseUsageAnswer_RecordedAnswers and every TestClaude_SelfTakenReading row now read it. Its seven-day reset rounds to 1796821200, the value the machine's status line stored for the same account, and the tier0 run of both tests passes."
  - id: F2
    status: open
    answer: The parent ruled it in scope, and the round's fixes left loginWithToken and TestUsageEndpoint_Contract as they were, so it is carried as fixer work with class design.
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/claudeengine/selfreading_test.go#loginWithToken
    summary: "loginWithToken still writes by hand a Claude Code credentials file whose claudeAiOauth.accessToken and expiresAt accountAccessToken parses, and no contract test holds that shape: TestUsageEndpoint_Contract (fix site, selfreading_contract_test.go#TestUsageEndpoint_Contract) skips when no registered account yields a token, so a renamed or retyped field reads as a skip, never a failure."
    fix: "In selfreading_contract_test.go#TestUsageEndpoint_Contract, right after registeredAccounts returns, loop over accounts: read filepath.Join(account.configDir, credentialsFileName) with os.ReadFile; on errors.Is(err, fs.ErrNotExist) continue; on any other error t.Fatalf naming the account number. Count each file read. Decode it into struct{ OAuth map[string]json.RawMessage `json:\"claudeAiOauth\"` }; t.Errorf, naming the account number and the field but never its value, when the decode fails, when claudeAiOauth.accessToken does not decode into a non-empty Go string, or when claudeAiOauth.expiresAt does not decode into an int64. After the loop, t.Skip only when no file was read (the darwin keychain case), with the message that no registered account holds a credentials file; keep the existing token search and its skip for the case where every file's token has expired. Add imports errors and io/fs. Then extend loginWithToken's doc comment with one sentence saying its file takes the shape TestUsageEndpoint_Contract checks on the machine's real logins. credentialsFileName is declared in accountpick.go in package claudeengine, the contract test's package; numberedAccount.configDir is set by registeredAccounts in accountregistry.go. Unverified: that the contract test then fails on a renamed field, since it takes tier3 and needs a real login, which this review did not run; and that PATTERN-test-stand-ins accepts a hand-written file held by a shape check, since the pattern names no such case."
  - id: F2
    severity: BLOCKING
    class: consistency
    location: internal/shuttleengine/claudeengine/testdata/usageendpoint/source.yaml:13
    summary: "The round's removal of both-windows.json and its source.yaml entry left the change description _lym/landing/summary.md stale: its Design decisions bullet Recordings still says both-windows.json is rebuilt in the live window's form and that source.yaml gives the source of each, a recording the diff no longer holds."
    fix: "In _lym/landing/summary.md, under ## Design decisions, in the **Recordings.** bullet, replace the two lines that open with `both-windows.json` is rebuilt in the live window's form and with `source.yaml` beside them gives the source of each, with the two lines: No recording holds a started five-hour window, since no account had one when the live answer was taken. and: `source.yaml` beside it gives its source. (keeping the backticks around source.yaml); leave the bullet's first two lines and source.yaml itself as they are."
---

### [BLOCKING] The hand-written credentials file has no contract test that fails when its shape drifts

**Location:** `internal/shuttleengine/claudeengine/selfreading_test.go#loginWithToken`, with the fix in `internal/shuttleengine/claudeengine/selfreading_contract_test.go#TestUsageEndpoint_Contract`.

**Issue:** `loginWithToken` writes `{"claudeAiOauth":{"accessToken":…,"refreshToken":"refresh","expiresAt":…}}` by hand.
`accountAccessToken` interprets that content, so the file stands in for Claude Code's credentials format, an outside thing.
`TestUsageEndpoint_Contract` reaches the real files only through `accountAccessToken`.
When every registered account's file stops yielding a token, for example after a renamed `accessToken` or a string `expiresAt`, the token stays empty and the test calls `t.Skip`.
A drift then shows as a skip, and the tier0 rows keep passing against a shape Claude Code no longer writes.
The parent ruled this finding in scope, and this round's commits do not touch either file.

### [BLOCKING] The change description still describes the deleted both-windows.json recording

**Location:** `internal/shuttleengine/claudeengine/testdata/usageendpoint/source.yaml:13`, the hunk that dropped the `both-windows.json` entry; the stale text is in `_lym/landing/summary.md`, `## Design decisions`, **Recordings.**

**Issue:** Commit d16b375 deletes `testdata/usageendpoint/both-windows.json` and its `source.yaml` entry.
The summary still says that `both-windows.json` is rebuilt in the live window's form and that `source.yaml` gives the source of each recording.
The diff no longer bears out either claim.
The claim also tells a reader that the change ships a rebuilt recording of an outside thing, which it no longer does.

## Focus notes

- Recordings: `testdata/usageendpoint` holds only `five-hour-not-started.json` and `source.yaml`.
  The recording is marked `rebuilt: false` with a live source.
  Its seven-day `utilization` 72 and its reset, 1796821200 once rounded, match what the machine's status line stored for account 1, `/home/knatte/.local/state/lym/claude-accounts/usage/1.json`.
  Both tier0 tests read it and pass (`lym gate test ./internal/shuttleengine/claudeengine -- -run …`, 10 passed, 1 skipped).
  No defect.
- Credentials shape: the contract test skips rather than fails on drift, and the decision record holds no added entry accepting the gap; carried as F1.
