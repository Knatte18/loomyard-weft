# lym rewrite: spot checks of an area, redo, and taking in the parent's changes

`rewrite-spot-checks` · Task · feature, fabric, stencil

Decision record: [Sketch](decision-rewrite-spot-checks.md)

Depends on: [`rewrite-worker-checks`](design-rewrite-worker-checks.md)

Filed from the Sketch `repo-rewrite`.

Takes: Settled blocks and their commits, the restore of paths and the trailer read from rewrite-settle, and the transcript checks of rewrite-worker-checks.
D4's checker is a fresh subagent of the coordinator that reads a sample and edits nothing; its default model is `opus[medium]`.
Delivers: D12: `checklist --add` with the checklist in every later worker and checker prompt, `redo --pilot`, the pilot's figures and the projection in `status`, and the refusals of `sample` and `verdict` without a valid approval. The rest stands since rewrite-divide, and the carried D1, D5, D12 flow holds as it does there.
D13: whole, with the checker stencil and the printed Agent call per checker. `verdict` applies D8's checks to the checkers' transcripts. An area with a dirty file that no worker explains cannot close, as D10 says, and an area that closes has its state committed to the records branch, as D15 says.
D16: `refresh`, with the fabric merge that stops before its commit. The spec's order of steps and the text in `docs/overview.md` come in rewrite-file-finish.
The read that decides whether a block is settled counts the reopening commits of `redo`, `verdict`, `reopen` and `refresh`.
The new merge is a function of its own, so `lym fabric merge-in` and its callers stay as they are.
Exports: The merge that stops before its commit in `internal/fabricengine`, called by `refresh` in `internal/rewriteengine` here.
The verbs `checklist`, `sample`, `verdict`, `redo` and `refresh`, called by the coordinator.

The part changes these packages:

- internal/fabriccore (about 90 changed lines)
- internal/fabricengine (about 260 changed lines)
- internal/rewritecore (about 380 changed lines)
- internal/rewriteengine (about 800 changed lines)
- internal/rewritecli (about 190 changed lines)
- contracts/stencils (about 90 changed lines)
