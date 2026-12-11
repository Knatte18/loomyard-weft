```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed. Three of them break something elsewhere.

**1. MEDIUM. The F5 cap makes D1's doc statement false.**
- **Changed text:** D6's new rule, "at most one line per budget kind each UTC day, whatever host an event names", and its Bound.
- **Summary:** Untouched D1 text still says the doc tells the operator that "D6 alerts the orch at each budget spent". Under the cap that stops being true:
  - Agent A trips `session_bytes` at 09:00 and an alert goes out.
  - Agent B, a different session, then spends its own `session_bytes`, or a second hub-day of `daily_bytes`, at 14:00. Nothing is sent until tomorrow's count.
  - The second bulk send is the event the alert exists for, and it goes silent for the rest of the day.
- **Evidence:** `_lym/discussion/decision-record.md:120` says "D6 alerts the orch at each budget spent". The changed D6 text caps lines per budget kind. tenter's `budget.go` reports `session_bytes` and `new_hosts` once per start, so separate starts produce separate events that the cap now swallows.
- **What would fix it:** cap only the events that name a host (`host_bytes`, `new_hosts`) and keep one line per start for the other kinds. Otherwise D1's statement has to change.

**2. MEDIUM. A refused intake close is never recorded, so every later intake run hands the same issue back.**
- **Changed text:** D1's bullets "A `lym board intake close` marked by `tenting.InsideEnv` refuses before any GitHub call or board write", and the stencil's "`failed` line at once … no retry".
- **Summary:** Because the refusal writes nothing to the board, the issue stays open and unrecorded. The next intake listing hands it to the agent again; under full autonomy the dobby starts intake on a timer. The agent closes it again, gets refused again and writes a new `failed` line. This repeats every run until the operator acts, and costs an agent session each time.
- **Evidence:** `internal/boardcli/intake.go:303-313`: `unrecordedOpenIssues` skips only issues in `recorded`. `RecordIntakeClose` (`intake.go:535`) runs only after `CommentAndClose` succeeds.
- **What would fix it:** a marked close records a held close on the board, so later listings skip the issue.

**3. LOW. The F3 refusal hits every revived strand that no shuttle run started, and the record files that as an open question rather than deciding it.**
- **Changed text:** D2's "A revival whose run record cannot be found refuses", and the new Open risks line.
- **Summary:** `RevivalWrap` is installed for every reed revival in the reed, batten and area wiring, not only for agent sessions. Under a policy declaring `account_dir`, a revived plain shell or program strand has no shuttle run, so it now refuses where before it ran wrapped. The proposal made a revival of a non-agent strand a refusal; the fix lists that as unread instead of deciding it.
- **Evidence:** the `SetRevival` calls at `internal/reedcli/cli.go:137`, `internal/battencli/wire.go:1376` and `internal/areacli/inside.go:273` cover every revival of the engine. `revivalLine` wraps any non-empty line.
- **What would fix it:** a strand with no run record gets an `account_dir` from the account a launch would get now, as D2 does for a code run started outside a session.

Tool calls:
- One `sed`/`grep` on `internal/boardcli/intake.go:300-330` and the decision record. My context lacked the body of `unrecordedOpenIssues`, and I needed to locate D1's "at each budget spent" line after the edits.

I created no throwaway repositories.
