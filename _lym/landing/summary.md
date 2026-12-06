# Gate call: reuse the lym build of unchanged source, read git status once

`lym gate test` paid two fixed costs on every call that ran no test at all:
it built `cmd/lym` again on every tier1 and tier2 call over a package whose tests use the binary,
and it ran `git status` of the worktree two or three times.
This change cuts both.

## What changes

**The stored `lym` build is keyed by its source.**
The hub's store of prebuilt binaries (`internal/gaterun/prebuild.go`) kept each binary under its content hash,
so `go build` and its link ran on every call even when nothing had changed.
The store now also indexes each binary by a key of its source (`internal/gaterun/sourcekey.go`).
The key hashes:

- the VCS stamp the binary carries;
- the build flags;
- the `go env` the build sees, without `GOGCCFLAGS`, which go renders from a fresh temp directory on every run;
- each module's `go.mod`;
- every file `go list -deps ./cmd/lym` names outside the standard library: the files it compiles and the files it embeds.

A prebuild whose key the store already indexes returns the stored binary and runs no `go build`.
A key that cannot be read, for example because `go list` fails, falls back to a normal build.
`PrebuildLym` now takes a `gaterun.LymBuild` struct in place of eight positional parameters.
Its `Stamp` field turns the index on.
A gate call stamps with HEAD's commit and whether the worktree is dirty, which is what the Go toolchain stamps.
The farm stamps with the caller's revision and modified flag, which its build already passes as linker flags.

**A call reads `git status` once.**
A capped call's front already records the tree identity (HEAD's tree and the dirty paths) in the run's `tree.json`.
The detached runner now takes the dirty paths from that record when HEAD's tree still matches it,
so it runs no `git status` of its own (`internal/gatecli/starttree.go`, `detachrun.go`).
A `--wait` call still reads it once itself.
That one reading feeds both the green record and the build stamp.
After a run, the green record checks only HEAD's tree before it records a pass;
it no longer runs a second `git status`.

## Design decisions

- The repeated `go vet` at tier2 stays.
  The vet is text at the head of the hub's tier1 and tier2 commands, not a gate step.
  Skipping it would need a new per-tier config key and a reinterpretation of every hub's commands.
  `go vet` already caches its results, so a repeat over `internal/gatecli` costs 0.14 to 0.29 s.
- Dropping the after-run `git status` opens one gap: an uncommitted edit to a tracked file made during a run no longer stops that run's pass from being recorded.
  A commit during the run is still caught by the HEAD-tree check,
  and a new untracked file still fails the run through the stray-file check.
  The gap is documented as a bound in the `gatecli` package doc.
- The key's `go env` input is everything but `GOGCCFLAGS`.
  An entry the key includes needlessly costs only an extra build,
  whereas an allow-list that missed an input could hand back a stale binary.
- A plain worktree of the hub's repository and a red-first checkout get no stamp, so they build every time, as before.
- No after figure of a whole call was taken.
  The gate's own code changed, and only a build of this branch could measure it.
  Installing that build is a production change, and running it against the live hub would make it the hub's config writer.

## Measurements

These are the calls before the change, on the base commit, two runs per tier.
Each is `lym gate test --host local --tier N ./internal/gatecli -- -run=^$ -count=1`, a call that runs no test on a package whose tests use the binary.
The two runs swap the order of the arguments, so the second is not carried over from the first.

| Tier | Run 1 | Run 2 |
|---|---|---|
| tier1 | 13.2 s, cold build cache | 5.1 s |
| tier2 | 5.1 s | 5.1 s |

On the same machine and tree, `go build ./cmd/lym` with a warm cache took 3.0 s of each call's 3.9 to 4.6 s tier wall time.
That is the step an unchanged source now skips.
`git status` took about 10 ms per run on an idle machine.

## Tests

- `TestPrebuildLymKeyedBySource` (`internal/gaterun`) runs real `go` builds of a small module through a wrapper that logs each `go` subcommand.
  A second prebuild runs no `go build` when nothing changed or only a `_test.go` file changed.
  It builds again after an edit to a compiled file or an embedded file, and after a change of stamp or an empty stamp.
- `TestStorePrebuilt/StoredBySource` covers the index lookup:
  it finds a stored binary and refreshes both entries' last use,
  and it reports nothing for a missing index entry, a binary that was pruned, or a name that is not an entry of the store.
- `TestGreenRunRecordPass` checks that a front's identity for HEAD's tree supplies the dirty paths, and that an identity for another tree falls back to `git status`.
- In `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild`, the `go` stand-in prints no `go env`, so the key cannot be read and every call builds.
  Its build assertions now skip the `go env` run the stand-in records.

## Merge danger

**Door:** two-way
**Blast radius:** gate
