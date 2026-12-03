# tmuxrec: record on this machine; a failed save names its host

Re-recording the tmux recordings with the command the recordings name could place the tier run on another host.
There the directory passed to `-tmuxrec.write` does not exist, and every scenario failed with `no such file or directory` for a path that exists on the caller's machine.
Nothing in the error said the write ran elsewhere.

## What changes

- `recordCommand` in `internal/testkit/tmuxrec/recordings_realtmux_test.go` now reads
  `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write <dir>`.
  The four recordings under `internal/testkit/tmuxrec/testdata/` carry the same command in their `source.command`, so they agree with the constant without a re-record.
- `tmuxrec.Save` names the host in a failed write: `tmuxrec: write recording on host <hostname>: <cause>`.
  The hostname comes from `machinename.Hostname`, the one sanctioned reader of the hostname.
- The package doc says the write runs only on the machine that holds the directory.
- `TestSave_FailedWriteNamesTheHostItRanOn` (tier 0) saves into a missing directory and pins the full error text.
  It fails on the old `Save`, whose error read `tmuxrec: write recording: open …`.

## Design decisions

- The command pins the run to this machine instead of the gate falling back to local when a path is absent on the remote host.
  The write directory is a test flag the gate does not parse, so pinning the run is the one fix confined to this package.
- The host goes into `Save`'s error rather than only into the test's `t.Fatalf`, so every caller of `Save` gets it.
- The real-GitHub recordings in `internal/testkit/ghrec` write into a directory the same way, but their command is left as it is: no failed save has been seen there, and the change stays with the tmux recordings.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
