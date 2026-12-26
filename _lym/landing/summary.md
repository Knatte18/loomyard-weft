# Check the caret before Enter at the folder-trust screen

A session could die at launch with "Claude Code didn't start because this folder isn't trusted."
Claude's trust screen opens with the caret on "No, exit".
The engine answered it with the arrow key and the Enter as one sequence, played from one pane capture.
When the pane lost the arrow key, the Enter confirmed "No, exit".

`TrustDismissSequence` now returns one step: the arrow key while the caret stands elsewhere,
or the Enter alone when the capture shows the caret on the accepting option.
The startup probe reads the pane again between the two, inside the same startup deadline, so a lost move is sent again.
The rule covers Claude's trust and bypass-permissions screens and Codex's folder-trust prompt, which could confirm "Quit" the same way.

That the arrow key was lost in the observed failure is inferred from the last pane, which still showed the caret on "No, exit".

## Design decisions

- The dismissal gap now spaces only two Enters with no move between them.
  A caret off the accepting option is never the screen just confirmed, so a move ends the gap.
  A second screen's Enter thus follows its move at the next probe instead of waiting the gap out.
- The pause after an arrow key is gone: each step is at most one key, and the next probe comes at least a second later.
- `Runner.AcceptStartupGate` plays one step per call and reports true only once it sent the Enter.
  Its one caller, the live Claude test in `internal/creelcli`, already calls it in a loop until it reports true.
- The probe's step moved from `wait.go` to `paneinputs.go`, and the line limit recorded for `wait.go` is lowered to match.

## Tests

`TestStart_GatesWithALostMoveThenALoneEOLMarkBoxTakeStartupKeys` replaces `TestStart_LoneEOLMarkBoxTakesStartupSends` and keeps its checks.
It drives a real start with Claude's own pane readings over a pane that loses the first move and then shows a second screen.
It asserts that no Enter goes while the caret is on "No, exit" and that the session starts.

Not run: the tests against a live Claude session, `TestSmokeTurnsHookCapture` and `TestSmokeCreelClaudeStrand`.

## Merge danger

**Door:** two-way
**Blast radius:** startup
