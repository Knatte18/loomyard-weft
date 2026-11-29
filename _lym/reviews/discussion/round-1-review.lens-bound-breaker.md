```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I tried to break each bound, guarantee and claim about existing code in the record.

**Claims attacked**
- D2 "never runs creel's mail delivery or idle waiter, so no bare `lym` from `PATH` … runs": **broken** (F1)
- D3 "`lym` path for hook commands" seam covers the hook verbs: **broken** (F1)
- D5 exemption "bounded to running `sh` over the D2 hook commands": **broken**, the bound reaches every `lym` verb those commands start (F1)
- D2 / AC "a replayed Stop event runs the events recording and never creel's commands": **broken** for hub launches (F2)
- D4 "every value lym chose is a placeholder … bound in tmux arguments … provider files and worktree effect paths": **broken** for the run id and derived path forms (F3)
- D4 "each sleep returns at once and advances the time by its duration": **broken** (F4)
- D3 bound "a pane environment that sets the stamp-time variable forges the stamp times of its own session's events, which move only that run's wait-loop time terms": **broken** (F5)
- D2 refusal of deletions, held against D7's fixer-fixed row: **broken** (F6)
- D2 "worktree writes … by comparing the bound roots", with each effect placed in order: **broken** for repeated writes (F7)
- D3 recording against the operator's logged-in config directory, and the Constraint "strip anything secret" against D6 "saves only one that replays": **broken** (F8)
- D2 "one capture file per invocation, so concurrent hooks never interleave": held for content; order against the parallel recording append is undefined (part of F7)
- D1 "no `shuttleengines.RecordReaders` reader is reached": held; only a session-end recorder reaches it, and the world sets none
- D3 "an unset seam keeps today's behaviour; no production launch path sets one": held as stated
- D4 "a replay out of answers ends … never hangs": held; the hook-side waits I found are bounded (the batching wait has a capped attempt count)
- D4 / D7 OS skip "as `tmuxrec.PlaySession` does": held as precedent, but it conflicts with PATTERN-test-speed (F9)

**Findings**

F1 — BLOCKING — design — `decision-record.md` D2, D3 and D5.
The hook verbs that D2 says replay runs call a bare `lym` from `PATH`, and D3's `lym` path seam does not reach them.
`batchingNudgeHookCommand` returns `"lym shuttle " + BatchingHookVerb …` (`internal/shuttleengine/claudeengine/batchingnudge.go:99`).
`editRecordHookCommand` returns `"lym shuttle " + EditHookVerb …` (`internal/shuttleengine/claudeengine/editrecord.go:27`).
`LymBinary` reaches only the python guard and the status line (`claudeengine.go:243`, `settings.go:266`, `settings.go:370`).
Counterexample: a replay over a scenario with edits or with the batching nudge on runs the operator's installed `lym` of another version, or fails with "not found".
That `lym` reads hub config and writes state files, so the D5 exemption's "`sh` only" bound lets through any `lym` on `PATH`.

F2 — MEDIUM — design — `decision-record.md` D2, and the Acceptance criterion "a replayed Stop event runs the events recording and never creel's commands".
In a launch that is told a board directory, as in the queue hub, the Stop recording and creel's delivery are one command string, so a selection by command cannot run one without the other.
Evidence: `creelFlagDirForHook` (`claudeengine.go:364-377`), `buildSettings` (`settings.go:598-605`), `creelStopHookCommand` (`settings.go:135-141`).
Counterexample: when the strand's mail flag stands, the replayed Stop pipes its input to bare `lym creel hook-read claude`.
If that exits 0, the command skips the events append, so the recorded turn end never lands and the run waits to its deadline.
When no flag stands, creel's `[ -f … ]` step still runs, against the criterion's wording.

F3 — BLOCKING — design — `decision-record.md` D3 and D4.
The runner's run id is random, D3 gives it no seam, and D4 lists no binding for it.
`newRunID` draws from `crypto/rand` and names the run directory (`internal/shuttleengine/rundir.go`).
That directory is in the launch pointer line (`claudeengine.go:219-224`) and in the settings and events paths inside every hook command, and D4 matches the pointer line.
tmuxrec's `Bindings.placehold` and `bind` are plain `ReplaceAll` over a fixed map set before the replay starts (`internal/testkit/tmuxrec/tmuxrec.go:205-232`).
That map cannot hold a value minted mid-run, nor derived forms such as Claude's encoded project directory inside a hook payload's `transcript_path`.
Counterexample: the first send of the pointer line carries `.lym/shuttle/&lt;new hex&gt;/prompt.md`, which matches no recorded call, so reed fails.

F4 — MEDIUM — design — `decision-record.md` D4.
Some sleeps and clock reads bypass the runner's clock.
`inputSleep` is a package var set to `time.Sleep` (`internal/shuttleengine/run.go:1590`).
It paces the submit settle, 300 ms by default (`run.go:1711`; `claudeengine.go:36`), and the pane probe (`run.go:1614`).
The run record's `CreatedAt` reads `time.Now` (`run.go:775`), and so does `ReadAgentActivity` (`activity.go:95`).
Counterexample: every send in a replay sleeps in real time without advancing the replay clock, so the claim fails.
A test cannot swap a package var under `t.Parallel`, against PATTERN-test-speed "Time is injectable".

F5 — MEDIUM — design (attack surface) — `decision-record.md` D3, the stamp-time bound.
The new variable is in no engine scrub, so reed's server inherits it from whichever process starts the server, and every pane on that server inherits it in turn.
PATTERN-test-isolation, "Hermetic servers": the server's environment is the process's, less the scrub; `shuttleengines.go` `claudeScrub`.
Counterexample: a shell or tier1 process that exports the variable and then boots reed forges the stamps of every session on the server, not only its own.
Stamp times also feed the edit-loop detection (`internal/shuttleengine/editloop.go:98`, `signal.At`), not only the wait loop.

F6 — BLOCKING — design — `decision-record.md` D2's deletion refusal against D6 `fixer-fixed` and D7.
The queue's culprit fixture gates on `test ! -e fail.txt`, so the only fix that passes it deletes a file.
Evidence: `failingGate` (`internal/loomcli/finalize_queue_integration_test.go:1733`); `fixingSeats.fix` runs `git rm -q fail.txt` and a commit (`:1849-1856`).
Counterexample: a live fixer that fixes this gate makes a deletion, and D2 refuses to save that recording.
Moving the gate to the kit's edit-based fixture changes the shared `culprit` and `failingGate`, which the bisect rows rely on (`:1736-1745`, `:1747-1777`); the record says nothing about that.

F7 — LOW — design — `decision-record.md` D2's effect model.
Finding writes by comparing the bound roots loses intermediate states.
Counterexample: two writes to one path between snapshots collapse into one; a file written and then restored, such as a conflict marker edit that is reverted, vanishes.
The order between a hook's capture copy and the recording append of the same parallel event is undefined, because Claude Code runs an event's hooks in parallel (`settings.go:123-124`).

F8 — MEDIUM — design (attack surface) — `decision-record.md` D3 (the recording world's config directory) and Constraints (stripping secrets).
The operator's logged-in config directory is shared with every live session on the account, and the record gives no rule for telling this session's provider files apart.
Counterexample: the hub's orch and strands write their own `sessions/&lt;pid&gt;.json`, transcripts and history in that directory while the `tier3` test runs, so their files land in `testdata`.
The registry layout is read in `internal/shuttleengine/claudeengine/resume.go:303-326`.
Stripping secrets by hand after D6's replay check commits a recording that was never replayed.
It also writes content into a recording, which PATTERN-test-stand-ins forbids ("writes no new content into one").

F9 — LOW — consistency — `decision-record.md` D4 and D7, the OS skip.
PATTERN-test-speed, "No test skips by design": a skip must name a prerequisite the host lacks.
OS-bound rows must instead sit in a file only that OS compiles, or be passed over before `t.Run`.
Counterexample: on another OS the moved queue rows skip at run time, which neither form allows.

Tool calls:
1. Read tmuxrec's `Bindings.placehold`/`bind`, the `ParseSessionSignals` callers and `run.go` 1700–1715, to test the binding and sleep claims; my context had only the symbol list.
2. Read `send.go` 445–470 and the `signal.At` readers, to test the stamp-time bound beyond the wait loop; my context had not traced those readers.
