```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions in the board entry's `## Goal` (lens code-scope). The record has no `Added after Discussion` entries, so the goal points are the whole set.

**Goal points**
- G1: press Enter only when a fresh capture shows the caret on the accepting option.
- G2: while the caret stands elsewhere, send only the moves and let the next poll read the pane again, inside the same startup deadline.
- G3: the gap between two dismissals must not hold the Enter back once the caret stands right.
- G4: Codex gets the same rule if it can press Enter on a refusing option.
- G5: a test drives the startup poll with a pane that ignores the first move. No Enter goes while the caret is on "No, exit", and the session starts once a later move takes.

**Per change**

| Change | Traces to |
|---|---|
| `claudeengine/startup.go`: `TrustDismissSequence` returns one key, either the move or a lone Enter | G1, G2 |
| `claudeengine/startup.go`: `gateSelectSettleMS` removed | forced by G2: no second key follows the move, so nothing uses the pause |
| `codexengine/pane.go`: same one-key rule, `optionMoveSettleMS` removed | G4; the condition holds, since the old code returned Up then Enter with the caret on "Quit" |
| `paneinputs.go` `dismissStartupGate`, `confirmsGate`, `gateConfirmKey`: only confirmations are spaced, and a move ends the gap | G3 |
| `dismissStartupGate`: separate log line for a caret move | forced by G2: a move alone is no dismissal |
| Gate step moved from `wait.go` to `paneinputs.go` | forced: `wait.go` is on the file-length ratchet and may only shrink, and G3 adds logic to this step |
| `cmd/lym/filelength_test.go`: 1933 to 1914 | forced by that move; `wait.go` is now 1914 lines |
| `Runner.AcceptStartupGate`: the bool now means confirmed, not sent | forced by G1 and G2: its one caller stops looping on true, so a move reported as true would leave the gate standing |
| Comments in `doc.go`, `engine.go`, `run.go`, `wait.go` | forced by G1 to G3 |
| `start_test.go`: `gatedPane` and the renamed start test with a lost move | G5 |
| `start_test.go`: second gate, 2 s assertion, `LivenessEveryNPolls` 1 to 10 | G3: a 10 s gap is what makes the assertion mean something |
| Both `TestTrustDismissSequence` tables | forced by G1, G2, G4 |
| `TestRunner_AcceptStartupGate`: new `moves` row | forced by the changed bool |

No change traces to nothing.

**Per goal point**
- G1: both engines' `TrustDismissSequence`, played from the capture of the same probe (`wait.go:1373-1374`).
- G2: both engines' `TrustDismissSequence`. `awaitStartup`'s deadline and tick cap are unchanged.
- G3: `dismissStartupGate` (`paneinputs.go:87-99`). An Enter that follows a move is never held. The gap still holds a repeat Enter with no move in between. I read that as inside the goal, because that capture may be a stale picture of the gate just confirmed.
- G4: `codexengine/pane.go:148`.
- G5: `TestStart_GatesWithALostMoveThenALoneEOLMarkBoxTakeStartupKeys`.

Every goal point is built.

**Findings:** none.

**Tool calls:** none.
