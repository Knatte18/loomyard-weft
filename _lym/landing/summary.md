# rewrite: review each block, and give a large file one Sonnet worker

`lym rewrite` takes over the settings that pilot runs on this repository arrived at for rewriting all of it.
The pilots' rewritten comments land with it.

## Defaults

`short` and `long` now run their workers on `haiku[medium]`, with a target of 75000 context tokens and a rate of 3.1 tokens per byte.
`long` leaves `sonnet[medium]`: with a reviewer behind it, Haiku serves both rounds for ordinary files.
The `doc` round keeps its defaults.

## A reviewer for each block

Each ordinary block of `short` and `long` gets a fresh `haiku[medium]` reviewer after its worker.
It reads the block's diff and files, puts back lost facts, warnings and exact names that became general words,
and corrects false claims.
The plan holds the reviewer's model, effort, prompt and diff path in the block's `review`,
and the lead writes the diff and starts the reviewer.
`lym rewrite check` passes such a block only when a reviewer started after the worker,
and holds both transcripts to the block's skills, model, effort and reads.

## Large files

A source file over `LargeFileBytes` would take a Haiku worker past 100,000 tokens of context, where a request costs far more.
It gets a block of its own, `large_file`, for one `sonnet[medium]` worker that rewrites the text of `short` and `long` in one pass, without a reviewer.
`divide` records which round took each large file, and the other round leaves it out.
The limit is a fixed size, so every round finds the same files large whatever `--rate` it is divided with.

With `--model` naming another model than the round's default, the reviewers run on that model too
and a large file is treated as any other.

## Prompts and coordinator text

The worker's rewriting points move from Go into the `rewrite-template-worker` stencil, and gain rules on keeping warnings and exact names.
The new stencils are `rewrite-template-reviewer` and `rewrite-fragment-bounds`.

The coordinator text now has the coordinator set right by hand only a false claim or a lost warning about what must not be done.
Other small lost facts can be read from the code or found in git, and they no longer count against an area.

## Rewritten comments

The rewritten comments are in `internal/termwindow`, `internal/friction`, `internal/state`, `internal/hubevents`, `internal/mergeresolve`,
`internal/reedengine/lifecycle.go` and `internal/shuttleengine/send.go`.
The recorded lengths in `cmd/lym/filelength_test.go` drop for the two files that got shorter.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
