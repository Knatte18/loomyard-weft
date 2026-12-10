```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries and no `## Rulings`. The Goal's Idea makes two points:
- **G1:** While an answerer works on a run agent's marked question, the module holds back loom's held-turn notice for that agent.
- **G2:** The module forwards that notice only if the answerer times out or fails and the question goes to the orch.

**Per change:**
- **C1: batching on the answerer's entry.** Traces to G1. This covers `batchHeldNotice` choosing the answerer over the wait, the new `answeredQuestionOf`, and the new `Held` field on `answererEntry` (`internal/autonomyengine/wait.go:110-137`, `:140-150`, `internal/autonomyengine/answerer.go:170-171`).
- **C2: hand-on mails the batched notice ahead of the question.** Traces to G2 (`internal/autonomyengine/answerer.go:440-448`). It forwards on escalate, deadline timeout, unreadable verdict, refused relay and a level drop. Each of these is a case where the answerer ends without an answer it can relay and the question goes to the orch, which is the Goal's "times out or fails".
- **C3: a relayed answer, or an answerer ended with no hand-on, drops the notice with its entry.** Traces to G2's "only if". The diff changes only the `relayAnswer` comment here (`internal/autonomyengine/answerer.go:395`), because the existing `removeAnswerer` and `addForward` already drop the entry.
- **C4: `endWait` also clears notices batched on the agent's answerers.** Forced by C1 (`internal/autonomyengine/wait.go:65-88`). It keeps the existing rule that a newer post of the agent's own, or a newer notice that gets mailed, supersedes a batched one. Without it a stale notice could reach the orch after a newer one.
- **C5: `mailBatched` takes a run and a notice instead of a wait.** Forced by C2, which needs a second caller (`internal/autonomyengine/wait.go:183-202`, `:173`).
- **C6: comment updates.** Forced by C1, C2 and C4, since those changes made the old text stale:
  - `doc.go` lines 74 and 125–128
  - the `forwardPost` comment in `mailbox.go` (lines 123–124)
  - the file header in `wait.go`, and the `endWait` and `batchHeldNotice` comments
  - the `Held`, `relayAnswer` and `handOnQuestion` comments in `answerer.go`
- **C7: tests.** Forced by the fix. This covers:
  - the new steps in `answerer_test.go` and its header line
  - the `postHeldNotice` and `lineOpening` helpers in `module_test.go:197-213`
  - the switch in `module_quiet_test.go:72` to the shared helper, which is the helper's second call site

**Per decision:**
- G1 is built by C1, with C4, C6 and C7 supporting it.
- G2 is built by C2 and C3, with C5, C6 and C7 supporting it.

Findings: none. Every change traces to G1 or G2 or is forced by one that does, and both Goal points are built.

One note for the handler, not a scope finding. Batching is gated on the `autonomy-route` row (`wait.go:113`), so where that row does not give lym the item (at `off`) the notice is still mailed while an answerer works. Whether that departs from G1 is a correctness and level-rule question for the code-correctness lens and the handler. It is not a change outside the asked-for scope.

Tool calls: none. I created no throwaway repositories.
