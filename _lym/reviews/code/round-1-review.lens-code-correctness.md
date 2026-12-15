```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete cases.

**Functions and branches traced**

1. `tenting.EndedOnReplacedPath` (`internal/tenting/replacedline.go:18`)
   - Real pane line: tenter v0.7.0 mounts under lym, so `printLine` writes `lym tenter: a process outside the start replaced, removed or renamed /home/u/.claude-account2/.credentials.json, a read-only path or pin, so its mount no longer holds; the start is ended; check the entry at …` (`cli/command.go:487-488`, `cli/watch_linux.go:220-222`, `cmd/lym/main.go:106-108`). With white space removed, the pane holds `tenter:aprocess…renamed/home/u/.claude-account2/.credentials.json,aread-only…ended` as a substring. Correct.
   - Line wrapped mid-word across rows: the rows join once white space goes. Correct.
   - Line naming another path: `renamed/work/.git/config,` differs from `renamed/home/u/…,`. A longer path that shares the prefix, such as `.credentials.json.bak`, fails at the `,` that follows the path. Correct.
   - Path holding `%`: the path goes in as a Sprintf argument, not into the format. Correct.
2. `Claude.LoginFile` (`internal/shuttleengine/claudeengine/loginrenew.go:194`)
   - Record missing, read error, or empty `ConfigDir`: returns `"", false`. Correct.
   - Default-directory account: `ConfigDir` is `~/.claude` (`accountenv.go:240-241`). The `account_dir` placeholder is filled from the same `launched.ConfigDir` (`claudeengine/tentaccount.go:96`, through `TentAccount.Dir` in `tentaccount.go:203-206`), so the path tenter names equals `LoginFile`'s path. Correct.
3. `Run.endedOnLoginReplaced` (`internal/shuttleengine/loginreplaced.go:55`)
   - Engine without `LoginFileReader`, or an untented record: false, and no capture is taken. Correct.
   - `recordMu`: `finalize` unlocks it at `wait.go:2029`, before `deathCause` runs at `wait.go:2035`, so there is no double lock. Correct.
   - `CapturePane` fails: logged at Debug, returns false, the run keeps no cause. Acceptable.
   - `EvalSymlinks` fails, or returns the same path: no second match. Resolves to a different path: one more match. Correct.
   - Pane holds a stale tenter end line from an earlier launch in the same strand: matches wrongly. See finding 1.
4. `Run.deathCause` (`internal/shuttleengine/loginreplaced.go:40`)
   - Login replaced while an API-error stall is also recorded: returns `login-replaced` with empty detail, so `APIError` is dropped and the step is not re-stepped as transient. This is intended.
   - No login line but a stall: returns the stall's cause and text, as before. Correct.
   - Neither: returns empty cause and detail. Correct.
5. `finalize` (`internal/shuttleengine/wait.go:2033-2036`)
   - Died and not stopped: both fields are set from `deathCause`. Died and stopped: skipped. Done or timeout: skipped. Correct.
6. `diedError` (`internal/shedadapters/multillm.go:241`)
   - `login-replaced`: wraps both `ErrAgentDied` and `ErrAgentDiedOnLoginReplaced`. Correct.
   - Empty cause: plain `ErrAgentDied`. API error with empty text: `%w (%w)`. API error with text: the final return. All correct.
   - `shedtransient.Class` matches neither `ErrAgentDiedOnLoginReplaced` nor the API-error branch here, so nothing re-steps the run. Correct.
7. `writerExit` (`multillm.go:317`) and the chair died path (`multillm.go:224`)
   - Both reach `diedError`. On the writer path, `writerResumeWayForward` follows the error's own `lym loom resume` text, so the way forward is named twice. Cosmetic, not a defect.
8. Tests (`wait_test.go`, `fakes_test.go`)
   - The `loginFileEngine` wrapper keeps `*fakeEngine`'s methods by embedding it.
   - The `deadPane` row with one `CaptureQueue` entry answers both this capture and any later one, since the last entry sticks. Correct.

**Findings**

1. MEDIUM, class `design`, at `internal/shuttleengine/loginreplaced.go:66-71`: a stale end line can give a false `login-replaced` cause.
   - The match reads the whole visible pane (`capture-pane -p`, `internal/reedengine/namerepair.go:198`) and takes no account of when the line was printed.
   - Under tenter v0.7.0, lym's own renewal ahead of expiry (`restartAheadOfLoginExpiry`, `loginrestart.go:175-185`) or a renewal after a failed login (`restartAfterLoginFailure`) replaces the login file from outside the tent. tenter then ends the start and prints the end line, and `relaunchUnderAccount` restarts the session in the same strand.
   - If that line is still on screen when the relaunched session later dies for another reason, the run reports `login-replaced`. Because that cause wins over an API-error stall, the transient re-step a stall would get is suppressed, and the halt reason blames another session on the account.
   - This depends on a relaunch reusing a pane whose old text stays visible; I did not confirm whether the relaunch clears the screen.
   - Evidence: `loginreplaced.go:40-41,66-70`; `loginrestart.go:89-105,175-185`; `wait.go:2033-2036`.
2. LOW, class `design`, at `internal/shuttleengine/loginreplaced.go:66-69`: a failed pane capture is logged only at Debug.
   - On a died tented run, a capture failure silently drops the cause, and the durable Info+ trace shows nothing about why the halt names no reason.
   - Evidence: `loginreplaced.go:67-68`.

**Tool calls** (no throwaway repositories created)

1. Grepped `tenter.go` and `accountenv.go`, and read tenter's `cli/watch_linux.go:95-120`: needed to know which path fills `account_dir` and how tenter keys the watched path.
2. Read `accountenv.go:228-256` and grepped the `AgentConfinement` callers: needed for the default-directory case and the source of the account directory.
3. Read `tentaccount.go:180-210` and the `numberedConfigDir` and `canonicalConfigDir` definitions: needed to confirm that `TentAccount.Dir` feeds the placeholder.
4. Grepped `TentAccount{` and `.Dir` in claudeengine: needed to confirm `Dir` is `launched.ConfigDir`.
5. Grepped reedengine for `capture-pane`: needed to know whether a capture includes scrollback.
