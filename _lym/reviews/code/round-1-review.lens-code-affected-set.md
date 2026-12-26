```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

**List: per change, the set found, covered or not**

1. **`mergeUsage`: an endpoint reading replaces the window at the same reset, lower or higher**
   - The callers are `writeUsage`, `writeSessionUsage` and `takeHubReading`. Covered: `takeHubReading` passes no `EndpointReadAt`, so it stays on the higher-only path.
   - The forecast readers tolerate a falling figure within one reset. `measureRates`, `weekPerWindowPoint` and `orchWeekRate` all clamp a fall to 0 with `max(…, 0)`. Covered.
   - `TestMergeUsage`, `doc.go` and `claude-accounts.md` are updated. Covered.
2. **New record key `endpoint_read_at`**
   - The rewrite goes through `internal/state`, as `PATTERN-tolerant-records` requires. Covered.
   - Fixtures that assert a whole record (`TestParseUsageAnswer_RecordedAnswers`, `TestClaude_SelfTakenReading`) are updated. Covered.
   - Records with no key read as 0, which gives the old status line behaviour. Covered.
3. **`readingStale` looks at `SelfReadAt` alone**
   - The callers are `launchroom.go`, `pickorder.go`, `accountenv.go`, `accountrow.go` and `accountreserve.go`. Their comments say only "stale reading", which still holds. Covered.
   - Tests that seed a fresh window beside a login could now have reached the live endpoint. The other tests' credentials files are empty, `{}` or hold only `refreshTokenExpiresAt`, and `accountkit` writes `{}`. None gives a token, so no request goes out. Covered.
4. **`RecordStatusLine` can leave the usage record unchanged**
   - The one production caller found is `claude statusline`. Its long help is not updated: finding 1.
   - The interface comments in `accountkeeper.go` are not updated: finding 2.
   - `recordLaunch` samples the stored record, not the payload, and its comment says so. Covered.
   - The ledger tests seed no `EndpointReadAt`, so they keep testing the old path correctly. Covered.
5. **Rule documents, stencils and commit messages**
   - No declared PATTERN change, and no `PATTERN.md` or `pattern/` text I found describes the merge or the staleness rule. Transcript and endpoint specifics stay inside `claudeengine`, as `PATTERN-shuttle-provider-seam` requires. Covered.
   - The diff changes no stencil.
   - The commit has a `Root-Cause:` trailer that names the defect the diff removes. It needs no departure trailer. Covered.

**Findings**

1. **LOW, consistency, `internal/claudecli/cli.go` (long help of `statuslineCmd`)**
   - Summary: the help says `statusline` "records the usage windows it reports for a registered account number in this machine's usage record". It names only `default` and an unregistered account as cases that record nothing. After the diff, a session with no answer since the last endpoint reading also records no window.
   - Evidence: the help text in `internal/claudecli/cli.go`, about lines 297–313, against `accountstore.go:166-173`.
   - Fix: add that case to the help text.
2. **LOW, consistency, `internal/shuttleengine/accountkeeper.go:69` and `:230`**
   - Summary: the `RecordStatusLine` interface comment says it "records, machine-wide, the usage that a status line call's payload reports", which is no longer unconditional. The `AccountUsage` comment says "the usage its sessions last reported". The stored figure is now often the engine's own reading, which overrides what sessions report.
   - Evidence: `accountkeeper.go:69-71` and `:230`, against `accountstore.go:145` and `:168`.
   - The `AccountUsage` wording was already loose before this diff. The diff makes it wrong in the ordinary case of running sessions.
   - Fix: say that the engine may leave out a reading older than its own, and call the figure the account's latest stored usage. Keep both provider-neutral.

**Noted, not a finding:** the comments on `AccountOverview` (`accountkeeper.go:77`) and in `internal/beamcli/doc.go` (about line 248) say reading the accounts writes only the registry seed and, in the second, the hub take. That was already untrue once the engine took its own readings, so this diff does not cause it.

**Tool calls (5)**

1. Grep for logins and tokens in tests: the context lacked whether other tests could now send a live request.
2. Grep of docs, patterns and comments for account usage readings: the context held only the narrower earlier search.
3. Read of `sessionledger_test.go` and a grep for `statusline` tests: the context lacked the other tests of `RecordStatusLine`.
4. Read of the CLI help, the `accountkeeper.go` types, the `beamcli` doc, the test logins and `accountkit`: these were hits from calls 1 and 2 whose text the context lacked.
5. Read of `StatusLineCall`, the engine's fields, the callers of the judging verbs and the remaining docs: the context lacked the callers outside the engine package.

I created no throwaway repository.
