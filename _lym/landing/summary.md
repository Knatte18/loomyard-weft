# tmuxrec: record command runs locally; failed save names its host

Closes #388

The record command in `internal/testkit/tmuxrec/recordings_realtmux_test.go` carried no `--host local`.
Run as written, the tier could be placed on the farm, where the directory it writes into does not exist.
Every scenario then failed to save with `no such file or directory`, and nothing in the failure said the run had left the machine.

## What changes

- `recordCommand` now reads `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- ...`.
  The four recordings under `internal/testkit/tmuxrec/testdata/` carry the command as their `source.command`, so each is updated to match.
  Only that field changes; the recorded sessions are untouched.
- `tmuxrec.Save` wraps a failed write with the host it ran on: `tmuxrec: write recording on host <name>: <cause>`.
  The cause stays wrapped, so `errors.Is(err, fs.ErrNotExist)` still holds.
  When the host name cannot be read, the error says so and carries that read error as well as the write's.
- The package doc now says the recordings are written only on the machine that holds the directory.

## Design decisions

- The command carries `--host local` rather than defaulting to local when the path is off the farm.
  The command is the one place a recording names its source, so a reader copying it gets the right placement without a heuristic.
- The host name comes from `machinename.Hostname`, the same source the rest of the repository uses to name a machine.

## Tests

`TestSave_FailedWriteNamesTheHostItRanOn` in `save_test.go` saves into a directory that does not exist.
It checks the error's prefix, which holds the host and the path, and that the cause wraps `fs.ErrNotExist`.
The cause's text differs between operating systems, so the test matches it by identity and not by wording.

## To check by hand

- `save_test.go`, `TestSave_FailedWriteNamesTheHostItRanOn`: the test matches the cause with `errors.Is`, but its `wantPrefix` still pins the `open <path>: ` text that `*os.PathError` writes.
  Confirm that is acceptable, or loosen it further.
- Re-run the record command on a machine with a farm configured, to see the recordings land locally.
  This was not run against the farm.

## Merge danger

**Door:** two-way
**Blast radius:** tmuxrec
