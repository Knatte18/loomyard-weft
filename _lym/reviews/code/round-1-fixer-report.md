---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1** (commit `ddcd58243`): `docs/overview.md` now ends the paragraph on the wait after a relayed answer with the hold while an answerer works.
  While an answerer works on a run agent's question, each held-turn notice of the agent is batched the same way, the newest one kept.
  It goes to the orch, ahead of the question, only on a hand-on.
  A relayed answer, an answerer ended with no hand-on, or a post or question of the agent's own drops it.
  Each clause was checked against `wait.go:79-86`, `wait.go:114-128`, `answerer.go:311-322` and `answerer.go:395-412`.
- **F2** (commit `c2dbdefb4`): the `handOnQuestion` comment in `internal/autonomyengine/answerer.go` now claims only what holds:
  the entry drops the notice once it is mailed, so a hand-on retried after a failed question send does not mail it again.
  The code order is unchanged.

Neither fix adds or changes a test, so nothing needed a red-check.
The gate on `./internal/autonomyengine` passed (tier0: 25 passed, 0 failed, 3 skipped), and `lym loom lint-comments` against the merge base reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
