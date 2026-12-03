```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision record's goal points and its added entry.

**Decisions → changes**
- **G1. Make the farmserve test's wait follow the event, not a time.** Built by C1.
- **G2. Make the listener's and server's waits settable from a test through a flag or environment value, so the gatecli farm flows run short.** Built by C2, C3, C4, C5 and C6.
- **G3. Time gatecli three runs before and after, then lower or drop the `package_budget_exempt` row, or say why it stays.** Built by C9, as the added entry A1 narrows it.
- **A1, the added entry "Leave for the gatecli timings".** The writer times the runs, the change description gives each run's time and load and the medians, and the orch sets the row. Built by C9.
  - The summary has six rows with time and load before and after, plus both medians.
  - The row is left alone and the summary says it is a hub config setting, so the diff leaves it to the orch as A1 says.
  - The "after" runs were timed at `6270f5b1a`, not HEAD. `git diff 6270f5b1a..HEAD` changes only comment lines, so those timings still hold for the finished branch.

**Changes → decisions**
- **C1.** `internal/farmserve/update.go` now starts a busy probe again until the binary is free, bounded by ctx, with a one-second ceiling between starts. The farmserve `doc.go` and the update integration test change with it. → G1
- **C2.** `cmd/lymfarm/main.go` adds the `-test-backoff` flag, and `DefaultBackoff` moves into `serveOptions` so the flag can override it. → G2, the server's wait.
- **C3.** `internal/farmlisten` adds `Options.DrainWait`, `TestWaitEnv` and `TestWait`, and updates `doc.go`. → G2, the listener's wait.
- **C4.** `internal/gatecli/farm.go` sets `DrainWait` from `TestWait()`. → G2, the subprocess reading the environment value.
- **C5.** `internal/gatecli/pair.go` lets `TestWait` replace `awaitListenerDrain`'s 1 s→8 s wait. → G2, judged in scope.
  - This wait runs in the `lym gate farm pair` subprocess, not in the listener or server.
  - But it is a farm flow's wait for the listener's drain, a production duration the flows waited out inside a subprocess. That is the entry's stated cause and purpose ("so the gatecli farm flows run with short waits").
- **C6.** The gatecli integration tests pass `farmWaitEnv` and `-test-backoff`. → G2
- **C7.** `internal/gatecli/doc.go` describes the pair's test wait. → forced by C4 and C5.
- **C8.** Commits `467261807` and `b71b82031` only re-break comment lines. → forced by C1–C7.
- **C9.** `_lym/landing/summary.md` holds the measurements. → G3 and A1.

**Findings**

None. Every change traces to a goal point or is forced by one that does, and every goal point and added entry is built.

**Tool calls**
1. `git diff --stat 6270f5b1a..HEAD` plus a scan for non-comment changed lines: I needed to know whether the commits after the timed head change code, which my context did not show.

I created no throwaway repositories.
