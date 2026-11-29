# TestFailBatch runs without git; verify parser survives interleaving

Two defects: one in a test fixture, and one in the production parser that reads verify logs.

## `TestFailBatch` runs in a tree with no `.git`

`TestFailBatch` in `internal/websterengine` failed in a tree exported with `git archive`, which has no `.git`.
Its fixture, `failBatchFixture`, left `WorktreeRoot` and `PaneCwd` empty.
Subtests that set suspect paths therefore resolved them against the test's working directory,
and `failBatch` ran `git check-ignore` in whatever checkout the test ran in.

The fixture now gives `failBatch` its own temporary worktree root and a pane cwd outside it.
A relative suspect path then resolves outside the worktree, records no blob, and no git call happens.
Its `Git` field holds a stand-in that panics on any call, so a regression fails in every checkout.
`TestFailBatch_RecordsSuspectBlobs`, the tier1 test that records blobs, sets a scratch repository and the real git.

## The verify parser survives interleaved output

The log of `lym gate test` interleaves the output of concurrent test binaries.
`ParseVerifyRun` in `internal/runplan/verifyparse.go` read it by position,
so another package's `ok` line discarded the `--- FAIL:` headers collected so far.
A named subtest failure degraded to a package identity whose tail showed unrelated passing tests.

A log holding the failure report of `lym gate test` now takes its test and package identities,
and their output, from that report, read by the new `gateslot.ReportedFailures`.
A subtest is named by its full path.
The positional read remains for output with no report,
and for a report that yields no Go failure, such as one listing only a build, vet or lint step.
It also completes a report that was cut at its line cap or has a tier or guard run naming no failure.

Closes #309

## Design decisions

- The fixture avoids git instead of building a scratch repository: a tier0 test spawns no process,
  and the tier1 test still covers suspect blobs against real git.
- The parser reads the failure report because position cannot attribute interleaved lines,
  and keeps the positional read because a verify command need not be `lym gate test`.
- The positional read still resets at every package result line,
  so no header or crash flag is carried past another package's `ok` line.
- A report-derived `Tail` holds the report's lines, which are the failure's first ones, not its last.

## Open risks

- A package in which the report names a failed test gets no package identity of its own,
  even if its test binary also crashed and left tests unrun.
- A report keeps only a failure's first few lines, so an error printed after much test logging is in the full log alone.

## To check by hand

- Reach of the parser change: `ParseVerifyRun` also serves callers outside `internal/websterengine`,
  such as `internal/weaverengine`, `internal/loomshed`, `internal/loomcli` and `internal/failuretrace`.
  Check that each accepts identities and tails taken from the report.
- Empty output across an `ok` line: `outputAboveHeader` in `internal/loomshed/verifygate.go`
  still starts a new block at another package's `ok` line.
  A test identity with an empty `Tail`, as from a log with no report, can then be quoted to the fixer with no output.
- Attribution between packages in `parseGoTestOutput` (`internal/runplan/verifyparse.go`):
  on an interleaved log read by position, a test header can be lost to another package's `ok` line.
  A header or crash line can also be credited to whichever package prints the next `FAIL` line,
  when no result line stands between them.

## Merge danger

**Door:** two-way
**Blast radius:** verify
