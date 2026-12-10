---
round: 1
ledger:
  - key: orch-md-omits-claude-and-agents-prompt-entries
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: replayer-claim-on-orch-md-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: orch-prompt-test-pins-static-wording
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: savelocked-doc-comment-omits-orch-prompt
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The diff adds `ORCH.md` beside `HEDDLE.md`, and the reviewer found it correct on every traced path.
Four findings stay open:
F1 asks the parent whether `ORCH.md` must also list the `claude-prompt` and `agents-prompt` entries an orch session gets;
F2 asks for a test that pins `Replayer.Claims` on `ORCH.md`;
F3 asks to drop the test's pins on the file's static wording;
F4 asks to name the orch prompt file in `saveLocked`'s lock comment.
F2 gates this round.
