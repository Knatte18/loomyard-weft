---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountrow.go#writeSettledRow
    summary: An auto row settling reaches judgeAccounts, and so the endpoint request of up to five seconds, inside updateAccountFile's lock on the hub account file, stalling every other row write and drop in the hub.
    fix: "In `writeSettledRow` (accountrow.go), after `accounts, letters, err := c.accountContext()` and its error check and before `updateAccountFile`, add `candidates, _ := letters.hubCandidates(accounts)` and `c.refreshStaleReadings(candidates)`, so the request runs before the lock and the refresh `pickRow`'s `judgeAccounts` makes under the lock finds each record marked as tried and sends nothing. Add one sentence to `writeSettledRow`'s doc comment saying it takes the stale readings before it holds the account file's lock. Unverified: whether a non-auto setting should skip the refresh; refreshing unconditionally costs at most one request per stale account per span."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description calls the door two-way, but the diff adds `self_read_at` to the machine-wide usage record every lym binary on the machine reads, which the change-description spec makes a one-way door."
    fix: "In `_lym/landing/summary.md`'s `## Merge danger` section, change `**Door:** two-way` to `**Door:** one-way`, leaving the line holding that word alone."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:333
    summary: The user reference still gives the status line as the one source of an account's usage reading and never says lym now sends the account's OAuth access token to Claude's usage endpoint when a reading is stale.
    fix: "In `docs/reference/claude-accounts.md`, after the bullet starting `- Every session lym launches, ... runs lym's status line.` (line 333), add a bullet saying: when an account's reading is stale, none of its windows read in the last ten minutes, an account judgment takes the reading itself from Claude's account usage endpoint with the access token in the account's `.credentials.json`; lym never renews the token, so a token near its expiry is skipped; a darwin login, held in the keychain, gives no token; a failed request is logged and the stored reading stands; each account is tried at most once per ten minutes across the machine's hubs."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/selfreading_contract_test.go:419
    summary: "`TestUsageEndpoint_Contract` takes `tier3`, which PATTERN-test-speed defines as a real LLM or desktop session, while the test needs the network and a logged-in Claude account; `tier4`, the network tier, runs at Finalize with the operator's login."
    fix: "Two choices for the run's parent. (a) Keep `tiergate.Require(t, 3)` and add one sentence to the test's doc comment saying it takes tier3 because it spends a real Claude login and is the operator's call to run, like a desktop session. (b) Move it to `tiergate.Require(t, 4)`, so Finalize runs it over a landing that reaches this package, with the operator's login on the landing machine, and skips it where no account holds a token."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/selfreading.go:358
    summary: "The endpoint's fractional `resets_at` is floored to a whole second, so a reset the status line stores rounded up, such as 13:00:00 for 12:59:59.747, makes mergeUsage drop the self-taken window as an earlier reset, and the stale reading stays."
    fix: "In `parseUsageAnswer`, pass `reading.ResetsAt.Round(time.Second).Unix()` instead of `reading.ResetsAt.Unix()` to `readWindow`, and say in its doc comment that the reset is rounded to the nearest second. In `TestParseUsageAnswer_RecordedAnswers` set `liveSevenDayReset` to `int64(1796821200)` and its comment to 2026-12-09T13:00:00Z, rounded; the both-windows resets are unchanged. Unverified: the status line's rounding of the same reset, since no status-line recording in the package shows a reset taken beside an endpoint answer."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountverbs.go:17
    summary: "The doc comments of `accountWindows` and `statusLineWindowLengths` still describe only the windows a status line reports, though `readWindow` now applies `statusLineWindowLengths` to the endpoint's windows too."
    fix: "Reword `accountWindows`'s comment to `accountWindows are the usage windows lym reads of an account, in the order they are shown.` and `statusLineWindowLengths`'s first line to `statusLineWindowLengths is the length of each usage window a status line or the account usage endpoint reports.`"
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/selfreading.go:304
    summary: "`accountAccessToken` takes a token whose `expiresAt` is 0 or missing as valid with no expiry check, and its doc comment does not say so."
    fix: "Add a sentence to `accountAccessToken`'s doc comment, after the one on accessTokenMargin: `A login that records no expiry gives its token unchecked.`"
---

The diff makes the change the board entry asks for.
Every account judgment, and each reservation before it takes the session ledger's lock, takes a stale account's reading from the usage endpoint with the account's own login.
The weighing the entry asks for is in the code's choices: no token renewal, the darwin keychain left alone, and every failure leaving the stored reading.
Every hunk traces to the entry or is forced by a hunk that does, and the tests pin the critical behaviours with literal expected values.

### [MEDIUM] Endpoint request runs under the hub account file's lock

**Location:** internal/shuttleengine/claudeengine/accountrow.go#writeSettledRow
**Issue:** `writeSettledRow` calls `decideRow` inside `updateAccountFile`'s closure (accountrow.go:119).
That reaches `resolveSetting`, then `pickRow` (accountrow.go:201), then `judgeAccounts` (accountrow.go:241), whose `refreshStaleReadings` (pickorder.go:299) sends a request bounded at five seconds.
The diff moves the request outside the session ledger's lock in `ReserveAccount` and `ReserveLaunchRoom`, but this path holds the hub's account file lock across it.
Meanwhile `DropAccount`, `restoreRow` and every other launch's row settling in the hub wait.

### [MEDIUM] Merge danger calls a one-way change two-way

**Location:** _lym/landing/summary.md
**Issue:** The spec at `_bolt/_lym/specs/loom/loom-final-summary-spec.md` says the door is one-way for a record format another binary reads.
The diff adds `self_read_at` to the machine-wide usage record under the per-user state directory, which every lym build on the machine reads and rewrites.
The record stays tolerant, since `internal/state` keeps an unknown key, but a revert does not take the field back out of the records.

### [MEDIUM] User reference omits the self-taken reading

**Location:** docs/reference/claude-accounts.md:333
**Issue:** The reference still names the status line as the only way an account's usage gets recorded.
The diff adds an outward request that carries the operator's own OAuth access token, and the operator-facing doc should say when it happens and what it reads.

### [MEDIUM] Contract test's tier is a choice for the parent

**Location:** internal/shuttleengine/claudeengine/selfreading_contract_test.go:419
**Issue:** PATTERN-test-stand-ins puts a contract test in the tier that needs the real thing, and PATTERN-test-speed's table names `tier3` for a real LLM or desktop session and `tier4` for the network.
This test needs the network and a real Claude login.
`tier3` keeps it a by-hand run, and `tier4` would run it at Finalize with the operator's credentials.
Neither row fits exactly, so which one is a ruling for the parent.

### [LOW] Floored fractional reset can lose the merge

**Location:** internal/shuttleengine/claudeengine/selfreading.go:358
**Issue:** The live recording's seven-day reset is `12:59:59.747607`, and `.Unix()` floors it to 12:59:59.
`mergeUsage` drops a window whose reset is earlier than the stored one, ReadAt included.
If the status line reported the same reset as 13:00:00, a stale account's seven-day reading would never be refreshed.

### [LOW] Window doc comments name only the status line

**Location:** internal/shuttleengine/claudeengine/accountverbs.go:17
**Issue:** `readWindow` applies `statusLineWindowLengths` to the endpoint's windows, and the contract test loops over `accountWindows`, but both comments still describe a status line's windows alone.

### [NIT] An unrecorded token expiry passes unchecked

**Location:** internal/shuttleengine/claudeengine/selfreading.go:304
**Issue:** `ExpiresAt == 0` skips the expiry check.
The behaviour is harmless: at worst one logged refusal per span, with the try marked.
But the doc comment promises a refusal near expiry and says nothing of this case.

## Rejected

- PATTERN-test-stand-ins' "version of the outside thing" missing from `source.yaml` (code-affected-set F1, BLOCKING): the outside thing is a server endpoint whose only version is the `oauth-2025-04-20` beta flag the request pins, and `source.yaml` names it. lym itself sent the request, not Claude Code, so a Claude Code version would not be the recorded thing's version.
- The endpoint's `utilization` as a rounded-up value beside `utilization_precise`: the rounding errs toward refusing, and the status line's own precision is unknown, so whether it inflates a stored reading is speculation.
- `http.DefaultClient` sending the bearer token on a redirect: Go drops `Authorization` on a redirect to a host that is neither the same host nor a subdomain of it.
