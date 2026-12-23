# lym rewrite settle: check a worker's block, commit or put it back, and measure it

`rewrite-settle` · Task · feature, fabric, git, shuttle, claude

Decision record: [Sketch](decision-rewrite-settle.md)

Depends on: [`rewrite-divide`](design-rewrite-divide.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md), [`session-windows-and-env`](design-session-windows-and-env.md), [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md)

Filed from the Sketch `repo-rewrite`.

Takes: The module, the state files, the claims with their tokens, the worker stencil and the anchors of rewrite-divide, and the sizing rule that takes measurements as input.
Today's transcript read behind shuttle's interface already gives each entry's model, token use, tool calls with paths and turn ends; only what it lacks for this part is added.
Delivers: D7: after each accepted block, `settle` recomputes the anchors of the file's pending blocks.
D9: each accepted block's peak context, start context and growth are read from its transcript and stored, and `divide` sizes by them; `status` counts the blocks past their target.
D10: `settle` with `--ended`, its refusal while the worker lives, and checks 1, 3, 4 and 6; the commit by path with its trailer, the empty commit, the restore to `HEAD`, the rejection count and the stuck block; `reopen` with `--agent` and with `--reason`; the rules on dirty files. Check 2, check 5 and the git guard of a lead's subagents come in rewrite-worker-checks. Until check 5 lands, `settle` does not prove that only comments changed, and no session can reach it, since no command files a rewrite task yet.
D15: a block counts as settled by its commit, whatever the state file says; a claim records its session's process, and a claim whose process is gone is settled or released by the next `next`, `settle` or `lead`. Stopping and resuming a live lead, and the attempt number, come in rewrite-file-finish. The commit names that `redo`, `refresh` and `verdict` write are read from rewrite-spot-checks on, and those of `--leave-out` from rewrite-file-finish on.
`status` lists areas and blocks with their state, each measured block's source bytes and peak context, and the open areas.
The fabric additions are general and hold nothing about a rewrite: a code-side commit by path with trailers that may be empty, a restore of paths to a given commit placed with the package's other destructive steps, and a read of the code side's trailer values after a given commit.
Exports: The code-side commit with trailers, the restore of paths and the trailer read of `internal/fabricengine`, called by `settle` and the state read in `internal/rewriteengine` here.
The lookup of a subagent's transcript by a text in its first message, in shuttle's transcript interface, called by `settle` here.
The verbs `settle`, `reopen` and `status`, called by the coordinator and its leads.

The part changes these packages:

- internal/gitrepo (about 110 changed lines)
- internal/fabriccore (about 60 changed lines)
- internal/fabricengine (about 200 changed lines)
- cmd/lym (about 10 changed lines)
- internal/shuttleengine (about 60 changed lines)
- internal/shuttleengine/claudeengine (about 160 changed lines)
- internal/rewritecore (about 260 changed lines)
- internal/rewriteengine (about 860 changed lines)
- internal/rewritecli (about 120 changed lines)
- contracts/stencils (about 30 changed lines)
