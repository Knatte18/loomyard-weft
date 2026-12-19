# Serve the production git reads of the fabric engine and loomcli through the in-process go-git reader

`git-reads-in-process` · Task · enhancement, git, gate, testkit · running · Code-Burler-Review

## Why

`lym gate report --since 2026-12-19` shows the fabric engine as the costliest package by git processes:
about 8,400 at tier1 and 7,000 at tier2.
The broad-flow test rewrites cut 8-36%, because most git processes are started by production code, not by test setup.
`internal/gitrepo/gogit.go` already reads objects in process through go-git with a shared object store.

## Change

- List every `git` process `internal/fabricengine` and `internal/fabriccli` start through `internal/gitrepo` in a tier1 run, grouped by subcommand.
- Move each read among them (rev-parse, cat-file, ls-tree, show, log, for-each-ref, merge-base and the like) onto the in-process reader.
- Keep writes, merges and pushes as git processes.
- Batch a write sequence into one process where git allows it.

## Done when

The fabric engine's tier1 git calls in `lym gate report` fall by half from 8,418, with no test dropped.

## How to run it

The change is wide: split the work by area and hand each to its own subagent, then join their results.
