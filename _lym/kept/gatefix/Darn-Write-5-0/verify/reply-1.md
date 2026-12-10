# Gate fix reply

Fixed both listed failures in `internal/heddleengine/render_test.go`:

- `TestRender/OrchPromptReachesOnlyOrchSessions`
- `TestRender/ShowAndPassagesWriteNothing`

Commit 5db5d3324 added the shipped `lym-orch-rules` entry (order 200, target orch-prompt),
so every orch session's passages and `Show(orch-prompt)` now open with it, ahead of the glossary.
The tests' expected lists did not include it.
They now expect the shipped orch rules text, read from the shipped layer by slug, first in the orch rows and in `Show(orch-prompt)`.
Non-orch rows are unchanged.
The tests still assert the same behaviour: orch sessions get the shipped orch-prompt passages, then their own ones.

Commit: `fix: expect the shipped orch rules passage in orch sessions' render tests`.
`lym gate test --gate darn-write` passes with no failures.
Nothing was left unfixed.
