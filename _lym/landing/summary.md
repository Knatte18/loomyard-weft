# Gate call: reuse the lym build on an unchanged tree, one git status

A `lym gate test` call over a package whose tests use the `lym` binary no longer runs `go build` of `cmd/lym` when the source is unchanged.
A call that runs on this machine also reads `git status` once instead of twice.

## Why

The speed study in `docs/research/speed/test-time-remeasure-2026-12-06/report.md` found two avoidable steps in a call's fixed cost.
The stored `lym` binary was keyed by its content hash, so every tier1 and tier2 call over a package whose tests use it ran `go build` and its link.
That is the study's median gap of about 3.1 s between such a call and one that does not use the binary (3.90 s against 0.76 s at tier1).
Each call also ran `git status` twice, 0.7 to 0.8 s, about 45 percent of a call with no test.

## What changes

- `internal/gaterun/sourcekey.go` adds a source key for a `cmd/lym` build.
  It hashes the VCS stamp the build carries, the build flags, the `go env` the build sees, each module's `go.mod`,
  and the name and content of every file the build compiles or embeds outside the standard library, as `go list -deps` names them.
- `internal/gaterun/prebuild.go` indexes each stored binary by that key, in a `source-<key>` entry beside the binary in the store.
  A later build whose key the store indexes returns the stored binary and runs no `go build`.
  A key that cannot be read, or a call with no store or stamp, builds as before.
- `gaterun.PrebuildLym` takes a `LymBuild` struct in place of its long argument list, which now also carries the stamp.
- `internal/gatecli/starttree.go` reads the tree a call starts on once: HEAD's tree and commit and the dirty paths.
  The green record and the `lym` stamp both use it, so the call's second `git status`, taken to check the tree again before recording a pass, is gone.
- A detached run's front already reads the dirty paths before it starts the runner.
  The runner takes them from the front's tree identity when its tree is HEAD's tree, so it runs no `git status` of its own.
  When the fixer's rewrite of that identity fails, the old identity is removed so the re-run reads the worktree itself.
- The research report and its index record the outcome.

## Measurement

The no-test baseline is the study's, taken on `internal/gitexec` at tier0 and tier1 and `internal/impactset` at tier2, with no after run:
the `lym` build costs about 3.0 s of a call that uses the binary, and the two `git status` runs 0.7 to 0.8 s.
No after figure is given.
A branch build of `lym` run against the live hub would write the hub's config, so none was run.
`TestPrebuildLymKeyedBySource` in `internal/gaterun/prebuild_integration_test.go` shows the build is skipped on an unchanged tree:
its second prebuild runs no `go build` and returns the first build's path.
The follow-up measurement of the gate call after this lands gives the after figures.

## Design decisions

- The key is the source the build reads, not the commit or the tree, so an unrelated dirty file does not force a build.
  The stamp is in the key because the binary carries it.
- The key is read before the build and again after it.
  A build whose source changed while it ran is stored but not indexed.
- The second `git status` is not replaced by another read: a pass is recorded when HEAD's tree is still the one the call started on.
  An uncommitted edit made during the run is not seen, which the doc comment of `stillOnTree` states.
- The repeated `go vet` at tier2 is left as it is.
  `go vet` caches its results, so a repeat costs 0.14 to 0.29 s on `internal/gatecli`, less than a new per-tier setting would save.
- A call with a checkout root builds another tree's code, whose stamp the worktree's tree does not give, so it always builds.

## To check

- The key does not read every input of a build; a cgo package's C compiler can change unseen (`internal/gaterun/doc.go` says so).
  The tree has no such package in `cmd/lym`'s dependencies today, which a reviewer may confirm with `go list -deps ./cmd/lym`.
- Run a call over a `lym`-using package twice on an unchanged tree and confirm the second logs `reused the stored build of lym`.
  `TestPrebuildLymKeyedBySource` covers the reuse.
  The tests in `internal/gatecli/green_integration_test.go` cover the single `git status` read:
  the front's tree identity gives the dirty paths, and a pass is recorded only while HEAD's tree is unchanged.
  None were re-run for this description.

## Merge danger

**Door:** two-way
**Blast radius:** gate

A revert undoes the change; the index entries it leaves in the farm's prebuilt store are ignored and pruned after their last use.
A source key that missed a build input would hand a stale `lym` to the tests of every call that uses the binary,
which then pass or fail against old code.
