# Count a bare git tag list as list-only in Burler

`burler-git-tag-list-mutating` · Task · bug, burler · running · Code-Burler-Review

## Seen

Quarry filed loomyard#452: `internal/burlerengine/cluster.go` `gitTagListsOnly` (build 9f75b6735) counts `git tag --sort=-v:refname`, with no operand, as git-mutating, though git runs it as a list.
It halted quarry's rust-glyphs Discussion-Burler-Review twice.

## Fix

Count a `git tag` call with no writing option and no operand as list-only, with a `cluster_test.go` case.