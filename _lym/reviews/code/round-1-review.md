---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/wait.go:98
    summary: "The dismissalGap docstring and the liveness_every_n_polls comment in template.yaml still say the gap spaces every startup-gate dismissal, but an Enter that follows a caret move is no longer spaced."
    fix: "In internal/shuttleengine/wait.go, reword the first line of the dismissalGap docstring to say it returns the spacing of two startup-gate confirmations with no caret move between them, and keep the clause on the probe's backoff ceiling. In internal/shuttleengine/template.yaml line 3, replace \"also spaces startup-gate dismissals\" with \"also spaces two startup-gate confirmations with no caret move between them\". Keep wait.go at 1914 lines or fewer, the limit cmd/lym/filelength_test.go records."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/startup_test.go:604
    summary: "The row \"a play that sends its first key and fails a later one starts the gap\" scripts Enter then Down, a sequence the changed Engine contract rules out, since the confirming Enter is now returned alone."
    fix: "In TestStartup_GateNeverClearsUntilWindowExpires, delete that row, the twice helper, the failKey table field and the failKey value passed to keyTimesReed, all of which only that row uses. In internal/shuttleengine/fakes_test.go, delete keyTimesReed's failKey field, the branch of its SendKey that reads it, and the doc comment sentence about it. Leave the other three rows as they are."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/startup_test.go:2571
    summary: "TestRunner_AcceptStartupGate still names the result sent and wantSent, but the bool now means confirmed, and the new moves row sends a key while expecting wantSent false."
    fix: "In TestRunner_AcceptStartupGate, rename the local sent to accepted and the table field wantSent to wantAccepted at every use, and change the failure message to \"AcceptStartupGate accepted = %v; want %v\"."
---

The diff makes the change the board entry asks for.
Both engines return either the caret's move or a lone Enter, and each step is read from its own probe's capture.
The startup deadline and tick cap are unchanged, and an Enter that follows a move is never held by the gap.
`lym gate test` over `./internal/shuttleengine/...`, `./cmd/lym` and `./internal/testkit/shuttlefake` ran tier0: 3867 passed, 0 failed, 27 skipped.
The tests against a live Claude session were not run in this review.

Answers to the focus questions:

- **Gate step.** A lost move is sent again and never followed by a blind Enter.
  A stale capture of a gate just confirmed is held for the gap, and a failed send leaves the state as it was.
- **Startup probe paths.** `awaitStartup` resets its sleep to the base interval when the capture changes, so the Enter follows a taken move at the next probe.
  A startup timeout of 0 could not pass a gate before the change either.
- **`AcceptStartupGate` callers.** The only caller, `internal/creelcli/smoke_llm_test.go`, loops on false.
  A gate pane reads as having no input box, so the loop reaches the confirming call.
- **Engine layouts.** Both adjacency bounds are 1, so one key is always enough, and the last match wins over scrollback.
- **Tests.** The new start test fails on the old sequence, whose first probe pressed Enter on "No, exit".
  It keeps the replaced test's prompt and load-message checks.
- **Comments.** F1 names the two texts left stale.

### [LOW] The gap's descriptions omit the exception for a caret move

**Location:** `internal/shuttleengine/wait.go:98`, and `internal/shuttleengine/template.yaml:3`

**Issue:** `dismissStartupGate` clears `run.dismissed` when it sends a move, so the Enter after it goes at the next probe.
The new start test asserts a second gate accepted 2 s after the first under a 10 s gap.
Both texts still state the old rule, and the one in `template.yaml` is what an operator reads when setting the key.

### [LOW] A gap test row scripts a sequence no engine may return

**Location:** `internal/shuttleengine/startup_test.go:604`

**Issue:** `internal/shuttleengine/engine.go` now says the confirming Enter is returned alone, and both engines return exactly one key.
The row's Enter then Down is wrong use of that contract, which the testing rules say gets no test.

### [NIT] The `AcceptStartupGate` test still says "sent"

**Location:** `internal/shuttleengine/startup_test.go:2571`

**Issue:** The method now reports whether it confirmed the gate.
The `moves` row sends `Down` and expects `wantSent` to be false, so the name contradicts the row.

## Rejected

- Two queued moves could carry the caret past the accepting option.
  An Enter goes wrong only if the pane drew the first move and still held the second unread a second or more later, and nothing read here shows that.
- A second gate that opens on its accepting option waits out the gap.
  That is the behaviour from before the change, and it keeps a stale capture from confirming the next gate.
- The Codex trial report under `docs/research/codex/engine-trial/` still records `Up`, `Enter`.
  It is a dated measurement, not a description of the current code.
- `gateConfirmKey` puts a key name in `shuttleengine`.
  The `Engine` interface itself defines the confirming key as Enter, so it is no engine's specific.
