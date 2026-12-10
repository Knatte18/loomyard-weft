---
round: 2
ledger:
  - key: orch-md-omits-claude-and-agents-prompt-entries
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: replayer-claim-on-orch-md-untested
    rounds: [1]
    status: resolved
  - key: orch-prompt-test-pins-static-wording
    rounds: [1]
    status: resolved
  - key: savelocked-doc-comment-omits-orch-prompt
    rounds: [1]
    status: resolved
---

Round 1 raised four findings against the diff that adds `ORCH.md` beside `HEDDLE.md`.
Round 2's fixes resolved three of them:
`TestReplayer` now pins `Replayer.Claims` on `ORCH.md`,
`TestRenderOrchPrompt` no longer pins the title or role-section wording,
and `saveLocked`'s comment names the orch prompt file.
One finding stays open for the parent: whether `ORCH.md` must also list the `claude-prompt` and `agents-prompt` entries an orch session gets.
It is a non-gating `decision` finding, and ruling `arbiter-r1-92f595` chose to keep `ORCH.md` as built.
