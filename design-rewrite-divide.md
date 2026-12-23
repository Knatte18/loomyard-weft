# lym rewrite: settings, dividing a repository into areas and blocks, the pilot approval, next and lead

`rewrite-divide` · Task · feature, config, stencil, shuttle

Decision record: [Sketch](decision-rewrite-divide.md)

Depends on: [`scribe-skill-switch`](design-scribe-skill-switch.md)

Filed from the Sketch `repo-rewrite`.

Takes: Nothing from another part. The scope is the decision record's D1, D4, D5, D6, D7, D9 and D12, less the clauses the delivers text leaves to later parts.
Two interfaces are fixed here for the parts after it. A rewrite task's worktree is known by one fixed mark line in the run's decision record, a constant of `internal/rewritecore` that this part reads and that the body stencil of rewrite-file-finish writes; the tests of this part write the line themselves. Settings, areas, blocks, claims, measurements and the approval are typed state files under `_lym/rewrite/`, written through `internal/state` under one lock, with the directory's name in `internal/lymdirs`.
No command files a rewrite task before rewrite-file-finish lands, so no session can start a half-built rewrite.
Delivers: D1: the module `rewrite` with its three packages, the refusal outside a rewrite worktree, and the verbs `start`, `set`, `divide`, `approve`, `next` and `lead`; every other verb comes with the part that builds its decision.
D4: the lead as a session started by `lym rewrite lead <area>` in process through the shuttle runner, with its role name, output file, closing report, deadline and strand on the area, and an entry in the parity table; the lead limit and the worker limit, counted under the lock; the worker and lead stencils. The verb refuses an area whose lead is live; stopping and resuming that lead comes in rewrite-file-finish. The checker comes in rewrite-spot-checks.
D5: whole, with the config module and its Guard keys. The refusals of `start` and `set` that rest on the coordinator's transcript and plugins, and the refusal of another engine, are D8's and come in rewrite-worker-checks.
D6: whole.
D7: areas, blocks, anchors, the split of large files and the rule that one file has one claim. `settle`'s recomputation of anchors comes in rewrite-settle.
D9: the sizing rule, with the starting values and with measurements as its input. Reading them from transcripts comes in rewrite-settle, so until then every size rests on the starting values.
D12: `divide --pilot`, `approve` with the commit of the state to the records branch, the lapse of an approval, and the refusals of `lead` and a non-pilot `next`. `checklist`, `redo --pilot`, the projection in `status` and the refusals of `sample` and `verdict` come in rewrite-spot-checks, and the refusal of `finish` in rewrite-file-finish.
`next` prints one Agent call per block with the model and effort the block's settings name, a description and a prompt that carries the claim's token; the Skill calls in that prompt come in rewrite-worker-checks.
`internal/commentproof` splits a source file into code tokens and comments with their anchors for each comment kind of the language table, with one registry entry per kind and a test that fails on a missing one. Its grammars are imported in this repository, since quarry keeps its own parser internal, and each package that comes to link them gets its row in the link guard's list in `cmd/lym`. The comparison of two versions comes in rewrite-worker-checks.
Exports: The comment kind of a language row, read by `internal/commentproof` here.
The splitter and anchors of `internal/commentproof`, called by `divide` in `internal/rewriteengine` here.
The dividing, sizing, claiming and approval rules of `internal/rewritecore`, called by `internal/rewriteengine` here.
The state files under `_lym/rewrite/`, written and read by the verbs here.
The verbs `start`, `set`, `divide`, `approve`, `next` and `lead`, called by the coordinator's session and its leads.

The part changes these packages:

- internal/langtable (about 90 changed lines)
- internal/commentproof (about 680 changed lines)
- internal/rewritecore (about 1400 changed lines)
- internal/rewriteengine (about 1140 changed lines)
- internal/rewritecli (about 520 changed lines)
- contracts/stencils (about 170 changed lines)
- internal/configreg (about 30 changed lines)
- internal/lymdirs (about 5 changed lines)
- cmd/lym (about 40 changed lines)
- internal/shuttleparity (about 40 changed lines)
