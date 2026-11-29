---
verdict: APPROVED
findings:
  - id: F1
    carries: F7
    origin: lens:bound-breaker
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:84
    summary: "D2's root comparison still picks up lym's own writes. `.lym/` sits inside the worktree root, and lym writes there while a session lives, outside the run directory D2 leaves out. The gate's verify files go to `verifytree.Dir` (`<anchor>/.lym/verify`), reed's state and locks to `<anchor>/.lym`, and the run-end stamp to the shuttle root. The scratch directory, a bound root, is `loomengine.LoomScratchDir` (`<anchor>/.lym/loom`), where `archiveStaleReport` renames a stale report. Each is recorded as an agent write, or refused as a deletion."
    fix: "In D2, make the worktree root's comparison git's view of the worktree: tracked files, and untracked files git does not ignore. That view leaves out `.lym/`, the `_lym` junction and the git directory through fabric's own `.git/info/exclude` (see the comment in `internal/fabricengine/mergestage.go`). Make the scratch directory a root only for the output files the session's spec names (`shuttleengine.Spec.OutputFiles`), not for the whole directory. Drop the sentence that leaves out the run's own directory under `.lym/`, since git's view already leaves it out. State the bound this leaves: an agent write under `.lym/` outside the spec's output files is neither recorded nor refused. Unverified: that every `hubforge` pair worktree carries the `.lym` exclude. I read only the fabric comment, not hubforge's setup."
  - id: F2
    carries: F8
    origin: lens:walkthrough
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:80
    summary: "D2 gives a hook invocation and the writes its snapshot first shows the same position, but D2 and D4 never say which fires first. D2 also never says how the recorder in the test process takes a snapshot \"at each captured hook invocation\", since the capture step is a shell command that only writes a file. If replay runs the after-edit hook before its write, `RecordEdit` hashes the old content. The batching verb then waits up to 80 ticks of 25 ms in real time for a call that is not in the transcript yet. A Stop hook that fires before the turn's last transcript write makes the turn-end readings differ from the recorded ones."
    fix: "In D2, say how a captured invocation gets its snapshot. For example, the recorder watches the capture directory beside the tmux calls and snapshots when a new capture file appears, and each capture file carries a sequence number so hooks keep their order. In D4, say that the file effects first shown at a hook's snapshot fire before that hook replays. State the bound: a write the agent made after the hook but before its snapshot fires before the hook too."
  - id: F3
    carries: F11
    origin: lens:existing-paths
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:140
    summary: "D3 says a process carrying the stamp-time variable stamps the events that feed the edit-loop watch, and D4 says hook stamps and the runner's clock share one time base. That is false for the edit records. The replayed `lym shuttle hook-edit` builds the Claude engine through `shuttleengines.EditRecorder` and stamps each record with `Claude.now`, which is `time.Now` (`claudeengine/editrecord.go:69`). The variable covers only `recordingCommand`'s `date` (`claudeengine/settings.go:478`). `watchEditLoops` then folds wall-clock stamps against `run.clock.Now()`, the replay clock."
    fix: "Pick one and state it in D3 and D4. (a) Add `Claude.RecordEdit`'s stamp to D3's stamp-time seam: the engine takes the variable when it is set, else the clock. Add that to the Scope Out line's list of production changes, and to the D3 `tier0` criterion beside the scrub assertion. (b) Or drop \"and the edit-loop watch\" from D3's bound and limit D4's one time base to the events file's stamps. State that edit records carry wall-clock stamps in replay, and that the world's runner sets no notifier (`shuttleengine.Runner.SetNotifier`), so `watchEditLoops` returns before it reads them. Recommended: (a), since (b) leaves the edit-loop watch untested over replay."
  - id: F4
    carries: F3
    origin: lens:walkthrough
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:229
    summary: "The landingshed scenarios' fixture still does not fix what the queue rows need from it. First, the report paths carry the row's name (`<row>-fixer-report.md` and `<row>-fix-review.md` under the scratch directory, `fixreview.go:194-195`). A recording made under a row other than the queue's `Finalize` replays its report to a file the row never reads, so the judge sees no report. Second, `fixer-fixed`'s gate file and edit are unbounded: a change `FixCap.Exceeded` flags (a test file, a `testdata` path, a build-configuration file, or more lines than the cap) sends the culprit row into a fix review that a `fixer-fixed` world cannot answer. Third, the fix-review rows keep their own `recordFixerChange` change, against D6's rule that every replaying test builds the scenario's fixture."
    fix: "In D6's fixture paragraph, add that each landingshed scenario runs under the `Finalize` row (`loomshed.NameFinalize`), the row the queue rows run, so the report file names match. Add that `fixer-fixed`'s gate file is a path `FixCap.Exceeded` lets through: no test file by `planparser.IsAnyLanguageTestFile`, no `testdata` path, no gate or build-configuration file. Its edit also stays within the culprit row's `landing.finalize_fix_max_lines` of 100, so the row lands without a fix review. In D7, have the fix-review rows build `fix-review-rejected`'s fixer change from the kit. Or narrow D6's one-fixture sentence to the fields a replay depends on, and say a fix-review row keeps its own change."
  - id: F5
    carries: F4
    origin: lens:bound-breaker
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:341
    summary: "The secret refusal matches the credentials file's whole content and each account variable's raw value. A secret reaches a recording inside JSON strings, such as a transcript line or a captured payload quoting a token, where it is escaped and never byte-matches. A single token field also escapes a whole-file match."
    fix: "In the Constraints' secret sentence, replace \"the content of the config directory's credentials file\" with each string value of that file. Say the recorder matches each such value, and each account environment variable's value the engine reads, in its raw form and its JSON-escaped form. Say the match runs over every recorded byte: tmux answers, hook payloads, provider files and worktree writes."
prior:
  - id: F1
    status: resolved
    answer: "D2 names the two bare-`lym` hooks and when they are installed, D5's spawn puts the world's `lym` first on `PATH` and bounds what that lets through, and a `tier1` criterion pins it."
  - id: F2
    status: resolved
    answer: "D3 adds a run-id source with `newRunID` kept when it is unset, and D4 binds the run id."
  - id: F3
    status: open
    answer: "The commit and the culprit rows' gate are fixed. The fixture still leaves out the row name that the report paths carry, and the fix-cap bound the culprit row needs to land; carried as F4."
  - id: F4
    status: open
    answer: "The fixed-differently bound holds: files outside the session's own are left out, and the replay check catches a needed one. The secret refusal it rests on matches only the raw whole-file content; carried as F5."
  - id: F5
    status: resolved
    answer: "D4 and D7 put recording-backed tests in files compiled only on the recordings' OS, and D7 states the move's bound."
  - id: F6
    status: resolved
    answer: "D2 replays the Stop command whole with the flag-file bound, and the criterion is reworded."
  - id: F7
    status: open
    answer: "The index-change definition holds. The root comparison still takes lym's other `.lym/` writes and the scratch directory's archived reports; carried as F1."
  - id: F8
    status: open
    answer: "Snapshot positions are stated against the tmux calls. The order of a hook against the writes its own snapshot shows, which F8 named for the edit hook's content hash, is still unstated; carried as F2."
  - id: F9
    status: resolved
    answer: "D4 names the derived forms and their rules, and a `tier0` test pins the project-directory rule."
  - id: F10
    status: resolved
    answer: "D3 moves `requireReadyAgentPane` and `playInputsSent` onto the runner's clock, and D4 states the transcript-time bound."
  - id: F11
    status: open
    answer: "The spawn's environment and the scrub are stated. The restated bound claims the variable stamps what feeds the edit-loop watch, which the edit hook's `Claude.now` stamp disproves; carried as F3."
  - id: F12
    status: resolved
    answer: "D5's `tier0` runs only the payload readers, and the events-file reading stays in `tier1`."
  - id: F13
    status: resolved
    answer: "D6 adds `fix-review-rejected`, and D7 names the fix-review rows and their config."
  - id: F14
    status: resolved
    answer: "D7 keeps a counting wrapper and names `internal/landingshed/fixerrun_test.go` as pinning the no-report end."
  - id: F15
    status: resolved
    answer: "D6 and D7 take the model choice and turn limit from the scenario definition."
  - id: F16
    status: resolved
    answer: "D8 changes the background's general section with the overview line."
  - id: F17
    status: resolved
    answer: "D6 names a real `fabricengine.Fabric` on a `hubforge` hub, D5 builds specs in the issuing modules, and Open risks records the queue hub check."
  - id: F18
    status: resolved
    answer: "Settled by the added entry \"Order against fabric-core-merge-landing\". That entry also asks for the peer to be named in Open risks, which the record does not yet do."
  - id: F19
    status: resolved
    answer: "Settled by the added entry \"Fallback when the tier3 recordings are not made\". That entry settles the first Open risks line, which still stands."
  - id: F20
    status: resolved
    answer: "D3 states the capture step's settings difference as its bound."
---

### [MEDIUM] Root comparison takes lym's own `.lym/` writes

**Location:** `_lym/discussion/decision-record.md:84`

**Issue:** `.lym/` is inside the worktree root. While a session lives, lym writes there outside the run directory D2 leaves out.
`verifytree.Dir` puts the gate's verify files at `<anchor>/.lym/verify`, and `reedengine`'s `stateDir` puts reed's state and locks at `<anchor>/.lym`.
The scratch root is `<anchor>/.lym/loom`, where `archiveStaleReport` renames a stale report.
The recorder saves these as agent writes or refuses them as deletions.
This carries round 1's F7, whose fix left out only the run directory and git's.

### [MEDIUM] No order between a hook and the writes its snapshot shows

**Location:** `_lym/discussion/decision-record.md:80`

**Issue:** A hook and the writes its snapshot first shows share one position, and neither D2 nor D4 orders them.
D2 also gives no way for the recorder to snapshot at a shell capture step.
A hook replayed before its write hashes the old content, and the batching verb waits about 2 s of real time.
A Stop hook that fires before the last transcript write gives turn-end readings that differ from the recorded ones.

### [MEDIUM] Edit-record stamps are outside the stamp-time variable

**Location:** `_lym/discussion/decision-record.md:140`

**Issue:** D3 and D4 claim that one time base covers the edit-loop watch's stamps.
`lym shuttle hook-edit` stamps through `Claude.now`, which is `time.Now` (`internal/shuttleengine/claudeengine/editrecord.go:69`).
The variable replaces only the `date` in `recordingCommand`.
`watchEditLoops` folds those stamps against the replay clock (`internal/shuttleengine/editloop.go`).

### [MEDIUM] The landingshed scenario fixture leaves out the row and the cap bound

**Location:** `_lym/discussion/decision-record.md:229`

**Issue:** Report paths carry the row's name (`internal/landingshed/fixreview.go:194-195`), and the fixture does not fix the row.
`fixer-fixed`'s change is not bounded by `FixCap.Exceeded` (`internal/landingshed/fixcap.go`).
The culprit row could then reach a fix review its world cannot answer.
The fix-review rows also keep their own change, against D6's one-fixture rule.

### [MEDIUM] The secret refusal misses escaped and partial secrets

**Location:** `_lym/discussion/decision-record.md:341`

**Issue:** A whole-file, raw-byte match misses a token quoted inside a JSON transcript line or a hook payload.

## Rejected

Each item below is a real gap, not a false positive.
None is raised because this is an incremental round: a new finding is raised only at BLOCKING, and no open prior finding covers these.

- bound-breaker B3: replay of every command for an event ignores each hook entry's matcher (SessionStart's compaction entry, PostToolUse's batching and edit matchers). It costs duplicate or extra hook runs, not a wrong outcome in the scenarios, so it falls below BLOCKING.
- bound-breaker B6: the commit kind does not require the commit's parent to be the branch head, so an amend could replay as a stacked commit. No scenario amends; LOW.
- interactions F-E: the added entry "Order against fabric-core-merge-landing" asks for the peer in Open risks, which does not name it. The entry itself carries the order to the plan writer; noted in prior F18's answer.
- interactions F-F: the added entry "Fallback when the tier3 recordings are not made" settles the first Open risks line, which the rubric would drop. The D6 and D7 criteria read as unconditional against the fallback. Noted in prior F19's answer.
- The duplicates were merged: existing-paths 1, interactions F-A, walkthrough F-W1 and bound-breaker B4 into F3. Existing-paths 2, interactions F-B, walkthrough F-W2 and bound-breaker B2 into F2. Interactions F-C and F-D with walkthrough F-W3 and F-W4 into F4. Bound-breaker B1 into F1, and bound-breaker B5 into F5.

## Focus verdicts

- Reed during a replayed boot: the boot poll, its deadlines and `byname` waits run on real time and sleep, and reed's lock and state files sit under the anchor's `.lym`. With a told tmux, `CheckTmuxFloor` and the server spawn are skipped, and the poll count follows the recorded has-session answers, as `tmuxrec` replays do today. That is not a defect; reed's `.lym` writes feed F1.
- Spawned processes: the hook commands run under `sh` with the world's `lym` first on `PATH`, `HOME` and `CLAUDE_CONFIG_DIR` on the world's tree, and the stamp variable from the replay clock. `hook-edit` and `hook-batching` need no hub and read no config (`internal/shuttlecli/cli.go`, `hookedit.go`), so the spawn's working directory widens nothing. A told tmux spawns no pane process. The edit stamp's clock is F3.
- Replay matching: the run id and session id come through seams, the project directory by the engine's rule, registry pids from the process seam, and the config directory as a placeholder. Transcript times stay as recorded under a stated bound, and edit stamps are F3. File-effect position against the tmux calls is stated; against hooks it is F2.
- What the recorder takes: provider files are bounded to the session's own and a closed list, and the run directory and git's are left out, but other lym `.lym` writes are not (F1). The secret refusal's match form is F5.
- D6 and D7 rows: gates, the commit, model and turn limit, the fix-review session and the row hooks' wrappers each reach their end. The report row name and the fix-cap fit are F4. The `tier3` merge surface is a real fabric on `hubforge`, and specs come from the issuing modules.
