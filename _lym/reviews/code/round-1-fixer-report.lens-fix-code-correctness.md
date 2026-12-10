```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's change set (the comment in `answerer.go` `handOnQuestion` and the overview sentences) through the fix-code-correctness lens.

no findings

Walkthrough of the changed text against the code in context:

- `internal/autonomyengine/answerer.go` `handOnQuestion` comment ("The entry drops the notice once it is mailed, so a hand-on retried after a failed question send does not mail it again."):
  - Mail and record write succeed, then `dispatch` fails. On the next tick `settleAnswerer` reaches `handOnQuestion` through `entry.HandOn != ""` with `Held == nil`, so nothing is mailed again. The claim holds.
  - `mailBatched` fails. `Held` stays and the retry mails it. The comment makes no claim about this case.
  - `putAnswerer` fails after a successful mail. This is the duplicate window, and the new comment no longer claims it away.
  - The change is a comment only: no signature or behaviour changed, so no caller is affected.
- `docs/overview.md`, the added sentences: each claim matches the code.
  - "Batched the same way, the newest one kept": `batchHeldNotice` overwrites `entry.Held`, and `wait.go:120-125` gates on `routed`.
  - "Ahead of the question, only on hand-on": `handOnQuestion` mails `Held` before `dispatch`.
  - "Relayed answer drops it": `relayAnswer` calls `removeAnswerer`.
  - "Answerer ended with no hand-on": both `removeAnswerer` paths in `settleAnswerer` drop it.
  - "A post or question of the agent's own": `endWait` clears `Held` on the asker's answerer entries (`wait.go:79-86`).
- The fix added no test, so there was nothing to red-check.

Tool calls: none beyond the context. No throwaway repository was created.
