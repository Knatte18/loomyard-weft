```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff. I ran one concrete case per changed function, branch and error path.

**List: function or branch, case run, result**

| # | Function or branch | Case | Result |
|---|---|---|---|
| 1 | `mergeUsage`, endpoint at the same reset | stored 26% / read 5%, and 5% / 9% | Replaced both ways. Correct. |
| 2 | `mergeUsage`, non-endpoint reading at the same reset | lower / higher | Lower only moves `ReadAt`; higher replaces. Correct. |
| 3 | `mergeUsage`, later / earlier reset, endpoint reading | 200 over 100 / 100 over 200 | Replaced / dropped. Correct. |
| 4 | `mergeUsage`, endpoint answer without a stored window whose reset is ahead | five-hour 98%, endpoint `null` | Keeps 98%. See finding 1. |
| 5 | `mergeUsage`, `EndpointReadAt` | stored 10 / read 0, and 0 / 20 | 10, 20. Correct. `takeHubReading` passes 0, so its merge counts as non-endpoint. Correct. |
| 6 | Same reset across the two sources | `12:59:59.747` rounds to 13:00:00 | Agrees with the evidence at hand. Both usage records on this machine hold whole-hour resets with a `read_at` later than `self_read_at`, so a later status line matched the stored reset. |
| 7 | `writeSessionUsage`, `EndpointReadAt` 0 | no endpoint reading ever | Merges as before, transcript not read. Correct. |
| 8 | `writeSessionUsage`, no answer since the reading | idle session, 26% over 5% | Record unchanged. Correct. An answer older than the reading cannot carry a genuinely newer window, so dropping the whole reading loses nothing. |
| 9 | `writeSessionUsage`, answered since | 6% over 5% | Raised. Correct. |
| 10 | `writeSessionUsage`, undecodable record / lock failure | zero record / error | Merges as new / error is wrapped by `RecordStatusLine`. Correct. |
| 11 | `answeredSince`, empty transcript path | `""` | Main file reads as no answer, but the subagents path becomes relative. See finding 2. |
| 12 | `answeredSince`, missing transcript or subagents directory | stat and `ReadDir` errors | False, as documented. Correct. |
| 13 | `newestAnswerAt`, empty file, malformed line, nil message or usage | size 0, bad JSON | Zero time or skipped, and the loop ends. Correct. |
| 14 | `newestAnswerAt`, last line over 64 KiB | first tail holds no complete line | Window doubles until found. Correct. |
| 15 | `newestAnswerAt`, zero-token entry last / bad timestamp | API error entry | Skipped, older answer taken. Correct. |
| 16 | `readingStale` | `SelfReadAt` 0, now-600 s, now-599 s | Stale, stale, fresh. Correct. |
| 17 | `refreshStaleReading`, two hubs at once | second re-checks under the lock | One request. Correct. |
| 18 | `refreshStaleReading`, request, parse or write fails, or no window | error returns | Try marked, `EndpointReadAt` unmoved, so status lines are not held back. Correct. |
| 19 | `refreshStaleReading`, status line raises the figure during the request | 27% stored at T+2, answer of 26% stamped T | Falls to 26%, but that session's answer is after T, so its next status line restores 27%. Self-heals. |
| 20 | `parseUsageAnswer` | both windows null | `EndpointReadAt` set, but the caller returns on no windows. Correct. |
| 21 | `RecordStatusLine`, undecodable payload | bad JSON | `read` is false, nothing written. Correct. |

**Findings**

1. **LOW, `decision`**, `internal/shuttleengine/claudeengine/accountstore.go:136`: a stored five-hour window survives an endpoint answer that gives that window as `null`.
   - **Case:** the stored five-hour window is 98% with its reset an hour ahead. The endpoint answers `five_hour: null`, meaning not started. The merge keeps 98% until the old reset, and the forecast goes on refusing sessions on it.
   - **Unproven part:** if an early provider reset clears the five-hour window to `null`, the too-high figure is not corrected at the first endpoint reading. Nothing I read shows that a reset does this.
   - **Scope:** the behaviour predates the diff, the goal speaks only of "the same reset time", and the change description names it as a choice. That is why it is LOW.
   - **Evidence:** `accountstore.go:135-139`, `selfreading.go:203` and `:221`, `selfreading_test.go:131-134`, `forecast.go:219-220`.

2. **NIT, `design`**, `internal/shuttleengine/claudeengine/activity.go:110`: an empty transcript path makes `answeredSince` list `subagents` in the working directory.
   - **Case:** `writeSessionUsage` documents `transcript` as "empty when it is not known". `filepath.Join("", "subagents")` is then a relative path, so an unrelated `subagents/*.jsonl` there could count as this session's answer. The sibling `launchActivity` returns early on an empty path.
   - **Fix:** return false for an empty path.
   - **Evidence:** `activity.go:108-117`, `accountstore.go:164`, `sessionledger.go:231-233`.

Tool calls: none. No throwaway repository was created.
