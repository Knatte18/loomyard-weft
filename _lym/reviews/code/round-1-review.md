---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/tenting/replacedline.go:12
    summary: replacedPathLine repeats the program name tenter as a literal although the package declares it as the named constant Program, against PATTERN-code-conventions
    fix: "In internal/tenting/replacedline.go, build the opening of replacedPathLine from the package constant Program (internal/tenting/tenting.go:60), e.g. `const replacedPathLine = Program + \": a process outside the start replaced, removed or renamed %s, \" + \"a read-only path or pin, so its mount no longer holds; the start is ended\"`. Also correct its doc comment: inside lym the pane line opens with the mount's command path, HostCommand then Program (`lym tenter: `), so say the line opens with Program, possibly after the host command, which the substring match tolerates."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shedadapters/bouncer.go#judgeDiedError
    summary: only the seat-table producer names the login-replaced cause; the Bouncer judge, Burler review and fix, the webster master and weaver strands still halt on a tented session's death without it, while the decision asks lym to halt the run with a reason naming it
    fix: "In internal/shedadapters/bouncer.go judgeDiedError, which already receives the judge's shuttleengine.Result, wrap shuttleengine.ErrAgentDiedOnLoginReplaced beside ErrAgentDied when result.DeathCause == shuttleengine.DeathCauseLoginReplaced (the same shape diedError in multillm.go uses), and add a row to the bouncer's died-judge test. For the Burler review and fix died paths (internal/shedadapters/burlerreview.go:482-498, burlerfix.go:336), internal/websterengine/runlevel.go:865 (MasterDiedError) and internal/weaverengine/strand.go:268, carry the run's DeathCause to where the failure text is built and name the cause there; unverified: whether burlerengine's result halves carry the shuttle Result's DeathCause, which I did not read. Where a producer is left out on purpose, say so in the change description's What changes section."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/loginreplaced.go:66
    summary: endedOnLoginReplaced matches tenter's end line anywhere on the visible pane, so a line left by an earlier start in the same strand, such as one lym's own login renewal ended before relaunchUnderAccount restarted the session, makes a later unrelated death read as login-replaced and suppresses the API-error stall's transient re-step
    fix: "Make endedOnLoginReplaced count only an end line the current launch printed. One way: record in the run's state, at each relaunch in relaunchUnderAccount (internal/shuttleengine/accountrelaunch.go:293), how many end lines naming the login file the pane already holds, and report true only when the death's capture holds more. Unverified: whether reed's relaunch of a strand clears the pane's visible text; if it does, the finding is void and the fixer should say so with the code that clears it. Add a wait_test.go row whose capture holds one stale end line above a later session's output and that expects no cause."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/loginreplaced.go:22
    summary: the decision asks that the pane line and the halt reason say the same, but the only pane line is tenter's own, which names the replaced file and neither the renewal by another session nor lym loom resume, and the diff writes no line of lym's own to the pane
    fix: "Leave the code in place and defer this finding to the run's parent, who rules on one of two choices: accept tenter's own end line as the pane line, since both name the replaced login file as the cause; or build a lym line in the dead pane or the run's notice that carries the text of ErrAgentDiedOnLoginReplaced."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/wait_test.go:329
    summary: the new rows' pane captures open with `tenter:` while a real pane line under lym opens with `lym tenter:`, so the fixture does not show the line the matcher must read
    fix: "In both new TestRun_Wait_Classification rows (wait_test.go:329 and :336), open the capture with `lym tenter: a process outside the start ...` so the fixture holds the line runTenter's mount prints."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/loginreplaced.go:68
    summary: a failed capture of a died tented session's pane is logged only at Debug, so the durable trace shows nothing when the halt silently loses its cause
    fix: "In endedOnLoginReplaced, log the CapturePane failure with logger.Warn instead of logger.Debug, keeping its message and fields."
---

### [BLOCKING] Program name repeated as a literal in the end-line matcher

**Location:** `internal/tenting/replacedline.go:12`

**Issue:** `replacedPathLine` opens with the literal `tenter: `.
The same package declares that name as `Program` (`internal/tenting/tenting.go:60`), and lym mounts tenter under that name (`cmd/lym/main.go:106-108`, `paneline.go:36`), so tenter's `printLine` opens the pane line with `lym tenter: ` (tenter v0.7.0 `cli/command.go:475,488`).
A rename of `Program` would leave the matcher silently missing every real line.
PATTERN-code-conventions requires a name that can go stale to be one named constant, never a repeated literal.
The doc comment also calls it the line tenter prints, though under lym the line opens with the host command first; the whitespace-free substring match is what makes it work.

### [MEDIUM] The cause reaches only the seat-table producer

**Location:** `internal/shedadapters/bouncer.go#judgeDiedError`

**Issue:** The amended entry asks that when tenter ends a tented start over the replaced login, lym halts the run with a reason naming it.
Only `diedError` in `multillm.go` reads `Result.DeathCause`.
`judgeDiedError` (`bouncer.go:1064`), the Burler died paths (`burlerreview.go:482-498`, `burlerfix.go:336`), `MasterDiedError` (`websterengine/runlevel.go:865-869`) and the weaver strand verdict (`weaverengine/strand.go:268-269`) still report a bare death.
The change description names only the seat-table producer and does not say the others are left out.

### [MEDIUM] A stale end line can misattribute a later death

**Location:** `internal/shuttleengine/loginreplaced.go:66`

**Issue:** The match reads the whole captured screen with no notion of when the line was printed.
Under tenter v0.7.0, lym's own renewals (`restartAheadOfLoginExpiry` and `restartAfterLoginFailure` in `loginrestart.go`) replace the login file from outside the tent and then relaunch the session in the same strand.
tenter ends that start and prints its end line first.
If that line is still visible when the relaunched session later dies for another reason, `deathCause` returns `login-replaced`, which wins over an API-error stall: the transient re-step is lost and the halt reason blames another session.
Whether the relaunch clears the pane is unverified.

### [MEDIUM] Pane line and halt reason: parent's call

**Location:** `internal/shuttleengine/loginreplaced.go:22`

**Issue:** The amended entry says the pane line and the halt reason say the same.
The pane holds only tenter's line (tenter v0.7.0 `cli/watch_linux.go:220-222`), which names the replaced file; the halt reason names the renewal by another session and `lym loom resume`.
The diff writes nothing to the pane, and the change description does not say how this point is met.
Whether tenter's line suffices is the parent's ruling.

### [LOW] Test captures do not show the real line's opening

**Location:** `internal/shuttleengine/wait_test.go:329`

**Issue:** Both rows open their capture with `tenter: `, while a real pane under lym reads `lym tenter: `.
A matcher anchored at a line start would pass these rows and miss every real pane.

### [LOW] Capture failure logged at Debug

**Location:** `internal/shuttleengine/loginreplaced.go:68`

**Issue:** When the pane capture fails, the cause is dropped and only a Debug line records why, so the Info+ trace gives no clue why the halt names no reason.

## Rejected

- The way forward appears twice on the writer path, from the error text and from `writerResumeWayForward`: cosmetic, the reason stays correct.
- The `wait.go` ratchet change in `cmd/lym/filelength_test.go`: it lowers the entry from 2155 to 2153, matching the file's net shrink, as PATTERN-file-length requires; nothing was loosened.
- The tenter v0.7.0 wording: `replacedPathLine` matches `cli/watch_linux.go:220-222` word for word, and the comma after the path keeps another read-only path, or a longer path sharing the prefix, from matching.
- The scope limits hold: `grants.yaml` and `go.mod` are untouched, and `shedtransient.Class` has no case for `ErrAgentDiedOnLoginReplaced`, so nothing retries or resumes the run on its own.
