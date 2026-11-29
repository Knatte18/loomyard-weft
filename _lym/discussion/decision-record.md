## Goal

````markdown
## From note `failbatch-test-needs-git`

### Seen

In the Septim bench (2026-11-29) the tree was sent by `git archive` with no `.git`, and `TestFailBatch` in `internal/websterengine`, a tier0 test, failed there.
The farm design in `remote-gate-farm` sends trees with no git checkout, so every tier would fail this test there.

### Idea

Make the test build the git repository it needs in its own temp directory, instead of reading the checkout it runs in.

## From note `verify-parse-interleaved`

Imported from [issue #309](https://github.com/Knatte18/loomyard/issues/309).

### What happened

The webster verify gate ran its verify command, `lym gate test`, and the first run failed on one subtest of `internal/battencli`.
The rerun passed.
The `webster-verify-triage` friction note and the integration triage section of the webster summary named only the package
`github.com/Knatte18/loomyard/internal/battencli`, not the failing test.
The output tail kept under that identity was the last lines before the package's `FAIL` line:
`--- PASS` lines, many from other packages' tests, and no failure message.

The log did name the test. In order, with line numbers from that run's verify log:

```text
1955: --- FAIL: TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted (0.98s)
1985: ok  	github.com/Knatte18/loomyard/internal/boardcli	8.232s
2136: ok  	github.com/Knatte18/loomyard/internal/burlercli	1.210s
2279: --- FAIL: TestBattenIntegration_GoneTaskWorktree (0.00s)
2351: ok  	github.com/Knatte18/loomyard/internal/boardengine/boardtest	8.395s
2420: ok  	github.com/Knatte18/loomyard/internal/cleanupcli	4.235s
2514: FAIL
2515: FAIL	github.com/Knatte18/loomyard/internal/battencli	19.341s
```

The failure report that `lym gate test` printed at the end of the same log named the package and subtest correctly.

### Why it is abnormal

`ParseVerifyRun` in `internal/runplan/verifyparse.go` assumes that one package's output is contiguous.
It starts a new package block at every `ok` line, so another package's `ok` line discards the `--- FAIL:` headers
collected so far.
The `lym gate test` log interleaves the output of concurrent test binaries, so that assumption does not hold.

Effects:

- A named test failure degrades to a package identity.
- The kept tail shows unrelated passing tests, so a reader of the triage note cannot find the cause and may read
  a real defect as environment flakiness.
- By the same rule, headers that survive can be credited to whichever package prints the next `FAIL` line.
  This was not observed here; it follows from the parser's logic.
- The same parser feeds the verify-failure findings that go to a fixer.

### What to do

Take the failing identities from something that survives interleaving: the failure report `lym gate test` already prints,
or its structured per-run results.
Alternatively, have the gate write each test binary's output as one contiguous block.
Add a parser case with another package's `ok` line between a `--- FAIL:` header and its package's `FAIL` line.

Provenance: task slug `fabric-core-teardown`; note `webster-verify-triage.md`.

````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-understates-parser-reach (class consistency, severity MEDIUM, open in rounds 1)
  - verify-gate-empty-output-across-ok-line (class design, severity MEDIUM, open in rounds 1)
  - verify-parser-cross-package-flag-leak (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
