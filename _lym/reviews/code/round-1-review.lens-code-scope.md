```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, mapping each change in the diff to the board entry's goal points.

**Per change:**
- **C1, cached status line command.** Covers `statusline.go` (`cachedStatusLineCommand`, `statusLineCachePath`, `writeStatusLineCache`, `statusLineCacheSpan`), the `RecordStatusLine` cache write in `accountverbs.go`, the `machineDir` plumbing in `Prepare`, `OpenLaunch` and `OperatorLaunch`, `lymdirs.ClaudeStatusLineDirName`, and the doc comments in `claudeengine/doc.go` and `dirs.go`. It traces to G0, the main ask that the status line start no lym process per refresh, and to G1, which asks for usage sampling to run less often.
- **C2, pruning removes the cache** (`sessionledger.go` `recordLaunch`, `removeStatusLineCache`). Forced by C1, since without it the cache files have no cleanup.
- **C3, the `claude statusline` verb skips the stencil seed and resolves the working directory once** (`claudecli/cli.go`, `claudecli/doc.go`). Traces to G0's fallback, "or one that costs close to nothing", for the calls that still run lym.
- **C4, `waitFarmStatus` polls every 250 ms instead of 10 ms** (`gatecli/farm_integration_linux_test.go`). Traces to G3.
- **C5, test updates** (`accountenv_test.go`, `command_test.go`, `sessionledger_test.go`, the new `statusline_integration_test.go`). Forced by C1 and C2.

**Per decision:**
- **G0, status line starts no lym per refresh or costs close to nothing:** C1 and C3.
- **G1, usage sampling less often or cheaper:** C1. Event-driven calls inside the 30 s span skip lym, and the timed run still samples once a minute.
- **G2, read run state from the dobby's and creel's records:** no change. That is sound: `statusBarLine` (`accountverbs.go:405-416`) shows only the account label and its usage windows, so there is no run state to move. The summary's Design decisions section says so.
- **G3, find the loop that polls `lym gate status` and cut its cost:** C4. No production Go caller spawns the verb; the grep over `internal`, run earlier from my inherited context, matches only error messages and doc lines. No stencil or script asks for it either: the one tool call below found it named only in docs and research reports. So the test wait loop is the only polling loop the repository holds, and the change fits the ask.

**Findings:** none. Every change traces to a goal point or is forced by a traced change. Each goal point is either built or shown not to apply. The record holds no `Added after Discussion` entries.

Tool calls:
1. Grepped the repository's non-Go files (md, yaml, sh, tmpl) for `gate status`, to check whether a stencil or script polls the verb. My context had only the Go grep.

I created no throwaway repositories.
