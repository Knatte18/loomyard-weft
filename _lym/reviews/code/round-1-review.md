---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/bindings.go#repinStaleBindingsLocked
    summary: After an upgrade, the stale-build re-pin moves the action row to status-format[3] but leaves every session an older build pinned at status 3, so those sessions lose their action row (HALT and the configured buttons) until each is booted or attached again.
    fix: "In `repinStaleBindingsLocked` (internal/reedengine/bindings.go), after the `statusFormatPinArgvs()` loop, re-pin the per-session line count on every session of the server, not only the op's own. List the sessions with `list-sessions -F '#{session_name} #{status}'` and, for each one whose `status` reads a line count other than `strconv.Itoa(len(statusFormats))` and other than `off`/`on`, issue `set-option -t =<name>: status <len(statusFormats)>`, non-fatal with a logger.Warn like the format pins. A session the operator never gave a multi-line bar must stay as it is. Extend `TestBindingsBuildStamp` in bindings_test.go (the stale-stamp row) so the fake answers the session listing with one session at status 3 and asserts the status pin to \"4\" is issued for it. Then correct the `## Merge danger` paragraph of _lym/landing/summary.md, which claims the bar shows the old three lines only until the first reed operation of this build. Unverified: whether a hub's tmux server can hold a session reed did not make; the `#{status}` filter above keeps the fix safe either way."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/testkit/tmuxrec/testdata/session-ends.json:1
    summary: The four tmuxrec recordings were edited by hand (new status-format[2], added status-format[3], status 4) while their source block still names the recording run of 2026-12-10; the added entry writes < and > literally where the recorder escapes them.
    fix: "Record the four files again from real tmux with the command their source block names, scoped to the package: `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write <dir>` with `<dir>` under `.scratch/`, then copy session-ends.json, session-not-started.json, session-paste.json and session-start-stop.json from there over internal/testkit/tmuxrec/testdata/ with Write. Each file's source date then names the run that produced it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1132
    summary: The slack module entry still says the bar shows autonomy as the auto off, auto halts or auto full toggle and that a click steps off, halts, full and back to off.
    fix: "Rewrite the sentence at docs/overview.md:1132 to match the autonomy section the diff already changed: in a prime's or a beam's session the bar shows one button per `beam.autonomy` level, `off`, `halts` and `full`, after the label `auto`, with the current level lit, and a click on a button sets that level through `lym config beam`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:54
    summary: The Merge danger section says a revert restores the toggle at the next reed operation of the reverted build, but an older build pins only status-format[0..2] and leaves this build's status-format[3], so a session still at status 4 draws the action row twice.
    fix: "Add a sentence to the `## Merge danger` prose of _lym/landing/summary.md, after the revert sentence: an older build's boot or attach leaves this build's fourth status line in place, so a session still pinned to four lines shows the action row twice until it is booted or attached by that build. Keep the `**Door:**` and `**Blast radius:**` lines as they are."
---

### [BLOCKING] The stale-build re-pin leaves sessions at three lines and hides the action row

**Location:** `internal/reedengine/bindings.go#repinStaleBindingsLocked`

**Issue:** The status formats are server-global, but each session has its own `status` line count.
`pinGeometryOptionsLocked` sets that count on its one target alone (`windowsize.go:139`).
It runs only from boot (`lifecycle.go:636`) and the attach pre-flight (`attach.go:100`).
`repinStaleBindingsLocked` runs on every op (`lock.go:256`) and re-pins all four global formats (`bindings.go:263-268`), but not any session's `status`.
So the first reed op of this build on a running hub puts the action row in `status-format[3]`.
Every other session an older build pinned still draws three lines, and its action row is gone.
Switching sessions from line 2 runs `switch-client` and no pre-flight, so the operator loses the HALT and configured buttons on every session they have not attached afresh.
The change description's Merge danger section says the old bar shows only until the first reed op of this build, which does not hold.

### [MEDIUM] tmuxrec recordings edited by hand under an unchanged source line

**Location:** `internal/testkit/tmuxrec/testdata/session-ends.json:1`, and the same lines of `session-not-started.json`, `session-paste.json` and `session-start-stop.json`

**Issue:** Every call the diff changes in these recordings was typed by hand.
The added `status-format[3]` entry writes `<` and `>` literally where the recorder writes `<` and `>`, which shows no recording run produced it.
Yet each file's `source` block still names the `TestRecordings_RealTmux -tmuxrec.write` run of 2026-12-10.
PATTERN-test-stand-ins asks that a recording name the run that produced it, and that a test write no new content into one.
The recorded answers are unchanged and the real-tmux contract test compares readings only, so nothing breaks at run time; that is why this is MEDIUM and not BLOCKING.

### [LOW] docs/overview.md slack entry still describes the stepping toggle

**Location:** `docs/overview.md:1132`

**Issue:** The diff updated the overview's reed watchdog line, the beam entry and the autonomy section, but this sentence still describes the `auto off`/`auto halts`/`auto full` toggle and a click that steps through the levels.

### [LOW] Merge danger omits the duplicated action row after a revert or an older build's attach

**Location:** `_lym/landing/summary.md:54`

**Issue:** An older build's `pinGeometryOptionsLocked` pins `status-format[0..2]` and `status 3` on its own target only.
This build's `status-format[3]` stays in place, so any session still at `status 4` draws the action row on the old line 3 and again on line 4.
The description says a revert restores the toggle "the same way", but it leaves this state unnamed.
No code in this diff can stop an older binary from doing this, so the fix is to name it in the description.

## Rejected

- The code-affected-set lens also raised the re-pin defect, at MEDIUM. It is the same defect as F1 and is merged into it at BLOCKING, because it hides the operator's HALT buttons on running sessions.
- The code-correctness lens filed its F2 (an older build leaves `status-format[3]` behind) as a code `design` finding at `windowsize.go`. This build's code cannot prevent an older binary's pins, so it is kept only as the description finding F4.

## Holistic notes (no finding)

- Fasit: there is one button per level with the current one lit, a click sets that level at once, and the bar's crowded third line now spans two rows. The bar already had three lines, so splitting line 3 into toggles and the action row is a fair reading of the entry's example split.
- The click path is sound. `#{q:mouse_status_range}` reaches `autonomy-set` by the same `#{E:...}` run-shell expansion as the Slack toggle's line (`panebin.go:245`) and the button line's `--range` (`panebin.go:222`); the latter is driven against real tmux by the HALT clicks in `bindings_integration_test.go`. `autonomy-halts`, the longest range name at 14 bytes, is inside tmux's 15-byte user-range limit. `autonomy-*` matches no other range name (shell, window, session, follow, slack, away, rc, `lymbtn*`). No real-tmux test clicks an autonomy button. That is a missing single-case test, which the rubric excludes from findings.
- setAutonomy's write-nothing branch keys on the effective level from `AutonomyWithRefusal`. When the level is inherited, set by a local override, or set by a legacy value, the orch already reads the clicked level, so writing nothing is correct and the message is true. A refused or unreadable read falls through to the write and its read-back.
- Tests: `TestAutonomyButtonLevels_SetTheClickedButtonsLevel` covers unknown arguments (`halts`, `autonomy`). The integration test clicks `full` twice, which covers the case where the orch is already at that level. The assertions dropped from `bar_test.go` are replaced by the exact `wantAutonomy` and `wantActions` checks, so no check got looser.
- File lengths are well under the cap. The diff declares no PATTERN changes.
