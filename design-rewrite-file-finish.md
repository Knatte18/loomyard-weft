# lym rewrite file and finish: file the task, print the coordinator's spec, restart a lead and close the rewrite

`rewrite-file-finish` · Task · feature, loom, docs, stencil, pattern, heddle

Decision record: [Sketch](decision-rewrite-file-finish.md)

Depends on: [`rewrite-spot-checks`](design-rewrite-spot-checks.md)

Filed from the Sketch `repo-rewrite`.

Takes: The mark line that names a rewrite worktree and the lead's launch from rewrite-divide, claims and `status` from rewrite-settle, the proof from rewrite-worker-checks, and area passes, `redo` and `refresh` from rewrite-spot-checks.
Delivers: D1: the verbs `file` and `spec`, which work outside a rewrite worktree, and the module's lines in `docs/overview.md`.
D2: whole. The body stencil writes the mark line of rewrite-divide.
D3: whole. The spec also says that the printed Agent call wins over the standing passage on subagent effort, as D8 asks.
D4 and D15: `lead` on an area with a live lead stops that session, settles or releases its claims and resumes it; a resume stays on the lead's account; the area's attempt number; the coordinator's steps after a resume, in the spec.
D14: `green`, `raise` with `--answer`, and the worker prompt's line that names `raise`.
D15 also: the state commit at `finish`.
D16: the spec's order of steps, and how a rewrite meets other runs in `docs/overview.md`.
D17: whole, with `--leave-out`, the refusal of `finish` without a valid approval that D12 asks for, and the new refusal of `lym loom sampler-done`.
D18: whole.
The entry PATTERN-repo-rewrite in `PATTERN.md` with its background file.
The live trial in the sandbox hub `lyt` is the operator's to run, once this part is built and before it lands.
Exports: The read that says whether a worktree's rewrite is started and has a valid pass, in `internal/rewriteengine`, called by `sampler-done` in `internal/loomcli` here.
The verbs `file`, called by the operator or the hub orch, and `spec`, `green`, `raise` and `finish`, called by the coordinator and its workers.

The part changes these packages:

- internal/rewritecore (about 160 changed lines)
- internal/rewriteengine (about 760 changed lines)
- internal/rewritecli (about 330 changed lines)
- internal/loomcli (about 90 changed lines)
- contracts/stencils (about 60 changed lines)
- contracts/specs (about 270 changed lines)
- internal/heddleengine (about 10 changed lines)
- docs (about 60 changed lines)
- pattern (about 35 changed lines)
