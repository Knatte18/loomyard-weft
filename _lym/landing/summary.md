# testkit: run every test binary through a leaf kit, not the tmux kit

Every test package's `TestMain` called `tmuxkit.Main`, so every test binary linked the tmux kit's imports.
A change to any package in that closure, such as `internal/lymdirs`, reached every tested package.
This change cuts the closure, so a diff-scoped run after a change to `agentname`, `dotgit`, `fsx`, `lock`, `logger`,
`lymcwd`, `lymdirs`, `weftname` or `testkit/tmuxkit` covers fewer packages.

## What changes

- New `internal/testkit/testmain` is the entry point every `TestMain` calls.
  It holds the run directory, the environment setup, the socket check, sweep and leftover scan, the shared-temp `.git` watch,
  the re-exec guard, the `/proc` probes, `KillPushersOnCleanup` and `BindStaleSocket`.
  Each package keeps its own `TestMain` setup.
- `internal/testkit/tmuxkit` keeps only the hermetic tmux server starts and `ServerEnviron`,
  and only packages whose tests use those import it.
- The flock primitives move to the new `internal/lock/oslock`, which imports no lym package.
  `internal/lock` keeps its tracked-tree refusal on top of them, and `FileLock` is now an alias of `oslock.Lock`.
- `internal/lymtemp` takes its run lock from `oslock`, so that lock has no tracked-tree refusal.
  Its directory sits in the system temp directory, never in a checkout.
- `internal/fswatch` no longer imports the logger, so an fsnotify error after the watch opens is dropped unlogged.
- The kit's finding lines now open with `testmain:`.
  The log reader in `internal/gateslot` matches the new prefix.
- The stray-cover check in `internal/hardenshed` now looks for `testmain.Main(` in a package's test files.
- A step loop (`recordTerminatingSignals` in `internal/shedverbs/loop.go`) now waits up to 4 seconds
  (`signalDeliveryBound`) for a terminating signal when `LoopSpec.EndedBy` reports a lym end that has not been delivered yet.
  The loop can see its step child dead first, and would then write a failed stop of its own.
  The race is older than this branch, but the branch needs the fix:
  the lym-end case of `TestLoopIntegration_ChildTreeDiesWithLoop` failed on it here.

## Reach before and after

Tested packages of the root module that a change to each package reaches, test imports included.
Before is out of 269 and is read from the import statements at the merge base.
After is out of 270, the added one being `testmain`, and is read from `go list` on Linux.

| Package under `internal/` | Before | After |
|---|---|---|
| `testkit/tmuxkit` | 269 | 15 |
| `agentname` | 269 | 130 |
| `dotgit` | 269 | 210 |
| `fswatch` | 269 | 270 |
| `fsx` | 269 | 205 |
| `lock` | 269 | 172 |
| `logger` | 269 | 203 |
| `lymcwd` | 269 | 210 |
| `lymdirs` | 269 | 220 |
| `lymtemp` | 269 | 270 |
| `proc` | 269 | 270 |
| `weftname` | 269 | 215 |
| `testkit/tiergate` | 269 | 270 |

`fswatch`, `lymtemp`, `proc` and `tiergate` still reach everything, because `testmain` imports them.
So do `testmain` itself, `lock/oslock`, `testkit/costkit`, `testcost`, `go.mod` and `go.sum`.

## Design decisions

- A new guard, `TestEnforcement_TestmainClosureReachesNoDirectoryNames`, holds the packages `testmain` links to closed import sets.
  `lymtemp` and `fswatch` are held by their own leaf tests.
- `tmuxkit` is the only kit allowed to import `testmain`.
- The tier purity and tmux spawn guards are loosened:
  the `/proc` probes, `KillPushersOnCleanup` and `BindStaleSocket` no longer count as tmux spawns, since none starts a server.
  `testmain.KillServer` still counts.
- A package can now break on a change that its narrowed import graph no longer links to it.

## To check by hand

- The signal wait in `internal/shedverbs/loop.go` (`recordTerminatingSignals`, `signalDeliveryBound`)
  is a change in loop behaviour beyond the import cut.

## Merge danger

**Door:** two-way
**Blast radius:** lym
