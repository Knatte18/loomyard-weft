---
verdict: BLOCKING
prior:
  - id: F8
    status: resolved
    answer: "pickRow now calls judgeStoredAccounts (accountrow.go:245), which reads the stored records alone; writeSettledRow, ReserveAccount, ReserveLaunchRoom and launchConfigDir each call refreshStaleReadings before updateAccountFile or updateCacheRecord(ledgerPath(...)), and no closure of either lock reaches refreshStaleReadings or judgeAccounts. The change description's sentence ending `so no request runs while either lock is held.` holds."
  - id: F9
    status: resolved
    answer: "selfreading_contract_test.go:49-50 now says the test takes tier3 and runs by hand only, since it spends a real Claude login and running it is the operator's call, as a desktop session's is: the reason PATTERN-test-speed gives for tier3 being by hand, applied by analogy to a substrate no tier names."
  - id: F10
    status: open
  - id: F11
    status: open
findings:
  - id: F1
    carries: F10
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/claudeengine/selfreading_test.go:34
    summary: "testdata/usageendpoint/both-windows.json is still an answer of an outside thing written by hand (source.yaml marks it rebuilt from no source, its percentages 23 and 41 and its resets invented), which PATTERN-test-stand-ins forbids; TestParseUsageAnswer_RecordedAnswers and every TestClaude_SelfTakenReading row read it, and the comment at selfreading_test.go:34 still says its resets carry no fraction though both carry .4129."
    fix: "Drop the hand-written recording and serve the live one. (1) Delete internal/shuttleengine/claudeengine/testdata/usageendpoint/both-windows.json. (2) In testdata/usageendpoint/source.yaml remove the `both-windows.json:` entry with its rebuilt, source and date lines. (3) In selfreading_test.go#TestParseUsageAnswer_RecordedAnswers delete lines 34-35 (the comment and `fiveHourReset, sevenDayReset := ...`) and the `both-windows.json` row (lines 42-45), leaving the `five-hour-not-started.json` row; the glob check then expects exactly that one file. (4) In TestClaude_SelfTakenReading change `newUsageEndpoint(t, \"both-windows.json\")` (line 181) to `newUsageEndpoint(t, \"five-hour-not-started.json\")`, and set `taken` to `usageRecord{Windows: map[string]usageWindow{fiveHourWindow: fiveHour(98, time.Hour), sevenDayWindow: {UsedPercentage: 72, ResetsAt: 1796821200, ReadAt: now.Unix()}}, SelfReadAt: now.Unix()}` with the comment `// 2026-12-09T13:00:00Z, the live answer's seven-day reset of 12:59:59.747 rounded to the second.` above the 1796821200 line: the live answer holds five_hour as null, so mergeUsage keeps the stored five-hour window as it stands and adds the seven-day window. selfReadingNow, 2026-12-06T15:00Z, lies within seven days of that reset, so readWindow keeps it. Cost: no recording then holds a started five_hour window; parseUsageAnswer reads both windows through one loop. Unverified: that TestClaude_SelfTakenReading still fails once refreshStaleReading stops writing the reading, since its taken-row assertion moves from two windows to one."
  - id: F2
    carries: F11
    severity: BLOCKING
    class: decision
    location: internal/shuttleengine/claudeengine/selfreading_test.go#loginWithToken
    summary: "loginWithToken still writes by hand a Claude Code credentials file whose claudeAiOauth.accessToken and expiresAt accountAccessToken parses, a stand-in of an outside thing's file that PATTERN-test-stand-ins forbids written by hand; no contract test holds its shape, since TestUsageEndpoint_Contract skips, never fails, when no registered account's credentials file yields a token, so a renamed field reads as a skip."
    fix: "The run's parent chooses; no recording of a real credentials file can stand unchanged, since it holds a live secret. Choice (a), accept the gap: the parent rules the hand-written credentials file acceptable and records that ruling; the code stays as it is. Choice (b), build what is missing: in selfreading_contract_test.go#TestUsageEndpoint_Contract, for each registered account whose config directory holds credentialsFileName, decode the file and fail with t.Errorf when claudeAiOauth.accessToken is not a non-empty string or claudeAiOauth.expiresAt is not a JSON number, the two fields accountAccessToken reads; skip only when no registered account holds the file, so a drift in the file's shape fails the contract test instead of skipping it; loginWithToken's doc comment then says its file takes the shape that contract test checks. Unverified: that PATTERN-test-stand-ins accepts a hand-written file held by a shape check, since the pattern names no such case."
---

### [BLOCKING] The rebuilt usage-endpoint recording holds invented content

**Location:** `internal/shuttleengine/claudeengine/selfreading_test.go:34`

**Issue:** Carried from F10, ruled in scope by the parent and untouched by the fixer.
`testdata/usageendpoint/both-windows.json` holds percentages and resets no real answer gave; `source.yaml` marks it `rebuilt: true` with no real source behind it.
PATTERN-test-stand-ins requires that what a stand-in of an outside thing answers is recorded, never written by hand,
and its rebuilt allowance covers content rebuilt from a real source, such as events rebuilt from a transcript.
This branch's own history shows the cost: the first rebuilt not-started answer had the wrong shape, and only the live answer corrected it.
The comment at line 34 also says the rebuilt resets carry no fraction, while the file holds `17:00:00.412895` and `08:00:00.412914`.
Dropping the rebuilt file and serving the live recording removes the invented content without a live run.

### [BLOCKING] The hand-written credentials file has no contract test holding its shape

**Location:** `internal/shuttleengine/claudeengine/selfreading_test.go#loginWithToken`

**Issue:** Carried from F11, held by the parent; no added entry settles it.
`loginWithToken` writes `{"claudeAiOauth":{"accessToken":…,"refreshToken":"refresh","expiresAt":…}}`, which `accountAccessToken` decodes, so it is a stand-in of Claude Code's credentials file, written by hand.
The existing tests' `{}` credentials files count only by their presence, which the pattern exempts, and are no precedent.
`TestUsageEndpoint_Contract` loops `accountAccessToken` over the registered accounts and calls `t.Skip` when none yields a token,
so a Claude Code release that renames either field makes the contract test skip while every tier0 row keeps passing.

## Rejected

- The lock question of the focus directive's first entry: no usage-endpoint request runs while the account file's lock or the session ledger's lock is held.
  `refreshStaleReading` holds only the account's usage-record lock, and only to stamp `SelfReadAt`; the request runs after that lock is released.
  `writeSettledRow`, `ReserveAccount`, `ReserveLaunchRoom` and `launchConfigDir` refresh before their locks, and `pickRow` and `admitAndReserve` judge from stored readings under them.
  The change description's lock sentence holds.
- `launchConfigDir`'s doc comment says it first takes the stale readings of the hub's accounts;
  in its no-worktree branch it takes them over every registered account through `unboundAccount`, and in its unreadable-registry branch it takes none.
  It writes no account file in any branch, so the lock claim holds; the inexactness is below BLOCKING, so this incremental round raises no finding on it.
- `TestUsageEndpoint_Contract`'s tier comment: tier3's definition names a real LLM or desktop session, and the test needs neither.
  The comment states the by-hand reason tier3 carries and draws the analogy openly, which is what F9 asked; no tier names a live provider endpoint.
