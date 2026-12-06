---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The pre-lock refresh narrows the window but does not close it, and the new doc comment states the remaining case wrongly; carried as F8."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
    answer: "Ruled in scope by the parent, but the fixer gave no disposition and the test still reads tiergate.Require(t, 3) with no reason for the tier in its doc comment; carried as F9."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
findings:
  - id: F8
    carries: F1
    severity: LOW
    class: design
    location: internal/shuttleengine/claudeengine/accountrow.go:113
    summary: "writeSettledRow's new comment says a request runs under the account file's lock only when a try could not be recorded, but such a try sends no request at all; a request still runs under that lock when an account's record ages past ten minutes between the pre-lock refresh and pickRow's judgeAccounts, which refreshes again inside updateAccountFile's closure, and the change description's claim that no request runs while either lock is held is false for that case."
    fix: "In internal/shuttleengine/claudeengine/pickorder.go, move the body of judgeAccounts after its c.refreshStaleReadings(accounts) line into a new method `func (c *Claude) judgeStoredAccounts(accounts []numberedAccount) ([]accountForecast, pacingSettings, error)` with the doc comment `judgeStoredAccounts returns the forecast of each of accounts at now, in their order, with the pacing settings it applied, from the stored readings alone.` plus the line `It reads the machine-wide usage records, the session ledger and each account's sample log.`; judgeAccounts keeps its refresh and then returns c.judgeStoredAccounts(accounts). In accountrow.go#pickRow call c.judgeStoredAccounts(candidates) in place of c.judgeAccounts(candidates). pickRow's callers are decideRow from writeSettledRow (accountrow.go:125, which already refreshes before its lock) and from launchConfigDir (accountenv.go:345, which holds no lock); so in launchConfigDir, after its accountContext error check and before readAccountFile, add `candidates, _ := letters.hubCandidates(accounts)` and `c.refreshStaleReadings(candidates)` to keep its refresh. Replace accountrow.go:112-113 with `// It takes the stale usage readings of the hub's accounts before it holds the account file's lock,` and `// and judges the accounts under it from the stored readings alone, so no request runs under it.` The change description's sentence ending `so no request runs while either lock is held.` then holds as written."
  - id: F9
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/claudeengine/selfreading_contract_test.go:47
    summary: "TestUsageEndpoint_Contract still takes tier3, which PATTERN-test-speed defines as a real LLM or desktop session, while the test needs the network and a logged-in Claude account, and its doc comment gives no reason for the tier; the parent ruled the prior finding in scope and the fixer left it untouched."
    fix: "Take choice (a) of the prior finding, which keeps the test out of every gate: in selfreading_contract_test.go, below the doc comment line `// They must be the fields the same window of every recorded answer holds, and the reader must take the live answer.` (line 48), add `// It takes tier3, run by hand only, since it spends a real Claude login and running it is the operator's call, as a desktop session's is.` Leave tiergate.Require(t, 3) as it is. Choice (b), tiergate.Require(t, 4), is not taken: tier4 runs at Finalize over every landing that reaches this package, and the test's check that the live answer holds at least one window fails for an account whose windows have all not started."
  - id: F10
    severity: BLOCKING
    class: decision
    location: internal/shuttleengine/claudeengine/selfreading_test.go:34
    summary: "testdata/usageendpoint/both-windows.json is a stand-in answer of an outside thing written by hand, its percentages 23 and 41 and its resets invented, which PATTERN-test-stand-ins forbids (what a stand-in answers is recorded from the real thing, never written by hand; the rebuilt allowance is the LLM session's alone); TestParseUsageAnswer_RecordedAnswers and every TestClaude_SelfTakenReading row read it, and the comment at line 34 changed this round says its resets carry no fraction though both carry .4129."
    fix: "The fix needs a live tier3 run, the operator's call, so it is the run's parent's to choose. Choice (a), build what is missing: the operator runs TestUsageEndpoint_Contract with LYM_USAGE_ENDPOINT_RECORD set to a directory, against an account whose five-hour window has started; the fixer then replaces both-windows.json with the written live.json cut to five_hour and seven_day, each to utilization, utilization_precise and resets_at; in source.yaml sets the both-windows.json entry to rebuilt false, a source naming that run and its date; and in selfreading_test.go sets fiveHourReset, sevenDayReset and the both-windows row's percentages from the new file's values, the resets rounded to the second, with line 34 naming those times as the live answer's resets rounded to the second; TestClaude_SelfTakenReading's taken record (lines 135-141) takes the same values. Choice (b), accept the gap: the parent rules the rebuilt recording acceptable and records that ruling; the fixer then only rewrites line 34 to `// 2026-12-06T17:00:00Z and 2026-12-10T08:00:00Z, the rebuilt answer's resets rounded to the second.` Unverified: that an account on the operator's machine has a started five-hour window when the run is made."
  - id: F11
    severity: BLOCKING
    class: decision
    location: internal/shuttleengine/claudeengine/selfreading_test.go#loginWithToken
    summary: "loginWithToken writes by hand a Claude Code credentials file holding claudeAiOauth.accessToken and expiresAt, which accountAccessToken parses, so it is a stand-in of an outside thing's file written by hand and held by no contract test, which PATTERN-test-stand-ins forbids; the existing tests' `{}` credentials files count only by their presence and are no precedent."
    fix: "No recording of a real credentials file can stand in unchanged, since it holds a live secret, so the run's parent chooses. Choice (a), accept the gap: the parent rules the hand-written credentials file acceptable and records that ruling; the code stays as it is. Choice (b), build what is missing: in selfreading_contract_test.go add to TestUsageEndpoint_Contract, for the account whose token it takes, a check that its real credentials file decodes with claudeAiOauth.accessToken a non-empty string and claudeAiOauth.expiresAt a number of Unix milliseconds within a year of now, the two fields accountAccessToken reads, so the shape loginWithToken writes is held by the contract test; loginWithToken's doc comment then says its file takes the shape that contract test checks. Unverified: that PATTERN-test-stand-ins accepts a hand-written file held by a shape check, since the pattern names no such case."
---

### [LOW] writeSettledRow's lock claim is wrong, and a request can still run under the account file's lock

**Location:** `internal/shuttleengine/claudeengine/accountrow.go:113`
**Issue:** Carries F1.
The round's fix refreshes the hub's candidates before `updateAccountFile`, which closes the common case.
Inside the closure, `decideRow` → `resolveSetting` → `pickRow` → `judgeAccounts` still calls `refreshStaleReadings`.
`readingStale` is judged against a fresh `c.now()` there, so a record whose newest `ReadAt` or `SelfReadAt` was, say, 9m58s old at the pre-lock check, and crosses ten minutes while the pre-lock requests of other accounts run (each up to five seconds), is stale under the lock and gets its request there.
The new comment says the request runs under the lock "only when a try could not be recorded", but `refreshStaleReading` returns without a request when the try's `updateCacheRecord` fails, so that case sends nothing.
The change description's "so no request runs while either lock is held" is false for the same race.
The ledger paths are clean: `ReserveAccount` and `ReserveLaunchRoom` judge through `judgeAccountsOver` inside the ledger's lock, which takes no reading, and `recordPick` and `accountswitch`'s row write hold their locks over no judgment.

### [MEDIUM] The contract test's tier is still unexplained

**Location:** `internal/shuttleengine/claudeengine/selfreading_contract_test.go:47`
**Issue:** Carries F4, ruled in scope by the parent, with no fixer disposition.
The file header says the test "is run by hand", but the test's own doc comment gives no reason it sits in `tier3`, whose definition is a real LLM or desktop session.

### [BLOCKING] The both-windows answer is written by hand

**Location:** `internal/shuttleengine/claudeengine/selfreading_test.go:34`
**Issue:** `source.yaml` marks `both-windows.json` as rebuilt "with no live answer at hand": its percentages and reset times are invented in the live answer's form.
PATTERN-test-stand-ins lets a test pick, order and cut recordings of an outside thing and write no new content into one;
its allowance for a rebuilt recording sits under the LLM session alone, and even there covers a recording derived from real data, such as events rebuilt from a transcript.
The comment on line 34, changed this round, adds a false statement: both resets in the file carry a fraction (`17:00:00.412895`, `08:00:00.412914`).
This is a new finding in an incremental round; the hunk at line 34 changed this round, and instruction-1 makes every violation of a listed constraint BLOCKING, which wins over the incremental round's rule where they differ.

### [BLOCKING] The credentials file loginWithToken writes is a hand-written stand-in

**Location:** `internal/shuttleengine/claudeengine/selfreading_test.go#loginWithToken`
**Issue:** `accountAccessToken` parses `claudeAiOauth.accessToken` and `claudeAiOauth.expiresAt` from the file Claude Code writes, and `loginWithToken` writes that file's content by hand for every `TestClaude_SelfTakenReading` row.
The repository's other tests write `{}` credentials files whose presence alone counts, which PATTERN-test-stand-ins exempts; this one is interpreted.
The hunk did not change this round: the constraint wins over the incremental round's changed-hunk rule here, as instruction-1 directs, and that conflict is recorded.

## Focus entries

- **Locks across the request.**
  Settled in F8: no path holds the session ledger's lock across a request, and `writeSettledRow` holds the account file's lock across one only in the ten-minute boundary race above.
- **Rounding of `resets_at`.**
  Not a defect as the code stands.
  On this machine the status line's stored seven-day reset for account 1 is `1796821200` (13:00:00Z), the value the live answer's `12:59:59.747607` rounds to, so `mergeUsage` sees the same reset and moves `ReadAt` forward rather than dropping the window.
  Every status-line reset in the machine's sample logs is a whole minute and steady across hundreds of samples.
  A self-taken reset would part from the stored one only if the endpoint's fraction strayed more than half a second from that minute, which the one live answer does not show.
- **Doc comments and the reference doc.**
  `accountWindows`, `statusLineWindowLengths`, `accountAccessToken`, `doc.go` and the new `claude-accounts.md` bullet match the code.

## Rejected

- Rounding the endpoint's reset to the nearest minute, matching the whole-minute resets the status line stores, would be sturdier than rounding to the second; with one live answer as the only evidence of the endpoint's fractions, that is no defect and no BLOCKING finding.
- `statusLineWindowLengths` keeps its name while `readWindow` applies it to the endpoint's windows too; its comment now says so, and a rename is not worth a BLOCKING finding.
- A row settled from a fixed letter refreshes the hub's accounts though it weighs none; the change description states it, and it costs at most one request per stale account per ten minutes.
