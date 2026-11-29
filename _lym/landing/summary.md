# TestFailBatch runs without git; verify parser survives interleaving

Two test-side defects, each with its own commit.

## TestFailBatch runs in a tree with no `.git`

`TestFailBatch` in `internal/websterengine` failed in a tree exported with `git archive`, which has no `.git`.
Its fixture, `failBatchFixture`, left `WorktreeRoot` and `PaneCwd` empty.
Subtests that set suspect paths therefore resolved them against the test's working directory,
and `failBatch` ran `git check-ignore` in whatever checkout the test ran in.
That made a tier0 test spawn git and depend on the surrounding repository.

The fixture now gives `failBatch` its own temporary worktree root and a pane cwd outside it (the reports directory).
A relative suspect path then resolves outside the worktree, records no blob, and no git call happens.
`TestFailBatch_RecordsSuspectBlobs`, the tier1 test that records blobs, already sets both fields to a scratch repository and is unchanged.

## The verify parser survives interleaved output

`ParseVerifyRun` in `internal/runplan/verifyparse.go` reset its package block at every `ok` and `?` result line.
Output that interleaves concurrent test binaries can put another package's `ok` line between a `--- FAIL:` header and its package's `FAIL` line,
so the header was discarded and the failure degraded to a bare package identity whose tail showed unrelated passing tests.
A passing or test-less package prints no column-0 `FAIL` header and no bare `FAIL` line,
so the parser now keeps the collected headers and flags across such lines and only moves the start of the package's tail.
A new `TestParseVerifyFailures` row puts an `ok` line, a `?` line and a second `ok` line between a failing subtest and its package's `FAIL` line, and expects the subtest identity.

## Design decisions

- The fixture avoids git instead of building a scratch repository: a tier0 test spawns no process, and real git behaviour for suspect blobs stays covered by the tier1 test.
- The parser fix stays positional rather than reading the gate's failure report, because the verify command need not be the gate and the parser must still read plain `go test` output.

## Open risks

- When two failing packages interleave, a header can still be credited to whichever package prints its `FAIL` line first; output gives the parser no way to tell them apart by position alone.

## Merge danger

**Door:** two-way
**Blast radius:** webster
