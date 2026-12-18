# Bump tenter to v0.11.0 and drop the replaced-binary restart

tenter v0.11.0's namespaces probe no longer mounts the running binary's own file.
Before, once an install renamed a new binary over the running one, `/proc/self/exe` read `<path> (deleted)`.
The probe could not mount that path, so tenter reported the `namespaces` layer missing and refused the start.
That refused every confined start made during an install, among them a pane start launched or revived through `Confinement.Argv` in `internal/claudecli/machine.go`.
The probe now clones `/dev` and `/dev/null` instead, so a start runs whatever happens to the binary's file.

The bump also makes the workaround for this bug in `internal/tenting` dead code.
`StartThroughReplacement` started tenter again when a start was refused for a missing layer and the binary's file had changed in the meantime.
It is removed, and the check start and the git runner's shell start now start tenter once.
The workaround only covered those two starts, never a pane start.

## Design decisions

- The fix belongs in tenter, so this change only bumps the module and adjusts what the bump changes.
- The host git test in `internal/fabricengine` used to start tenter from an unlinked binary to trigger the missing-layer refusal.
  That start now runs, so the test asserts it runs, both for an unlinked binary and for one replaced while it starts.
- No start on a working machine reaches the missing-layer refusal any more.
  Its check, that the refusal names the layer and does not read as an unapproved policy, moves to `TestHostGitStartRefusal` in `internal/tenting`, which feeds the refusal tenter's own line.

## To check by hand

- The `internal/fabricengine` host git test needs a kernel that enforces the `namespaces` layer and skips the subtest on any other.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
