# Read a gate target from the worktree root when the tier's dir lacks it

`lym gate test ./services/api` on a tier with `dir: services/api` ran no test.
The target went verbatim to a command that runs in the tier's `dir`,
so the test runner looked for `services/api/services/api` and failed in setup with `directory not found`.
The fault has nothing to do with running under tenter: any call with such a path failed this way.

## What changes

- Without `-C`, a target path that names nothing in the tier's `dir` is read from the worktree root.
  When it exists there and lies in the tier's `dir`, the run gets it relative to that `dir`:
  `./services/api` becomes `.`, and `./services/api/handlers/...` becomes `./handlers/...`.
- A stderr line names the tier, the targets as typed and the targets as read.
- Each tier of a call resolves the targets against its own `dir`, so one call can reach tiers with different dirs.
- A `--gate` key of scope `marked` and the importer vet of a `--guards` call read targets the same way.
- The rule is in `internal/gatecli/targetpath.go`.
  The package doc and the `-C` flag's help state it, and the trial report that recorded the failure notes the fix.

## Design decisions

- A path that exists in the tier's `dir` keeps its meaning, even when the worktree root holds the same path.
  Calls that worked before run the same targets.
- A call with `-C` names the directory its targets are relative to, so its targets stay as typed.
- A path outside the tier's `dir`, a path that exists in neither place, an import path and an absolute path stay as typed.
  The test runner reports those as before.
- Paths are read from the worktree root and not from the caller's working directory, because a tier's `dir` is relative to the root too.

## To check by hand

- A target with a suffix after the file name, such as pytest's `tests/test_x.py::test_a`, names no existing path and stays as typed.
  Check that this limit is acceptable (`rerootTarget` in `internal/gatecli/targetpath.go`).

## Merge danger

**Door:** two-way
**Blast radius:** gate
