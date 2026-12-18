# Bump tenter to v0.11.0 and drop the replaced-binary restart

A pane start launched or revived through `Confinement.Argv` could be refused for a missing namespaces layer
while an install renamed a new `lym` over the running one.
The cause was tenter v0.10.0's namespaces probe, which mounted tenter's own binary by its file name.
The probe in tenter v0.11.0 no longer depends on the binary's path, so bumping the module is the fix.

The bump leaves the workaround for that defect without a cause, so it is removed:

- `tenting.StartThroughReplacement` and its limit on the number of starts are gone.
  The host git shell in `internal/gitexec` and the check start in `internal/tenting` now start tenter once.
- The missing-layer refusal of host git now says to make the machine enforce the layer as before and then run the command again.
  It no longer opens by advising a plain rerun.
- `pattern/PATTERN-tent-git-writes.md` no longer describes the retry.

The host git subtest, now `AnUnlinkedOrReplacedBinaryStartsWithEveryLayer`,
expects a start from an unlinked binary to succeed, where it expected a refusal before.
It no longer asserts the missing-layer refusal that names the layer and an approved policy, and no other test asserts that text.

To check by hand:

- The module bump does not force the restart removal in `internal/tenting/missinglayer.go`,
  `internal/tenting/tenting.go` and `internal/gitexec/runner.go`: confirm that no start still needs the restart.
- `## Host execution` in `pattern/PATTERN-tent-git-writes.md`:
  confirm that it no longer says a start from a replaced binary is tried again.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
