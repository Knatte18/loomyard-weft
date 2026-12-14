# Gate fix reply

Fixed both listed failures in one `fix:` commit, test files only.

- `TestGateTest_ScopeFlows`, the `--card` tier1 step: the expectation for the card-key call now includes the `tier0` vet run over `./user`, the package importing the card's packages.
  The second finding (the run record) came from the helper `runRecordOf` taking that vet run's summary line for the tier's own; it now skips vet lines.
- `TestGateTest_LiveFlowsOverOneHub`, the unreadable-directory step: a `--guards` call with explicit targets prints a no-parent-branch notice before the refusal.
  The test now requires that exact line and parses the envelope after it, recorded as a `Loosened-Check` trailer.

Verification: both tests pass at tier1, `lym gate test --gate darn-write` exits 0 and `lym loom lint-comments` is clean.
The gate run skipped `TestNextestJUnitContract` because `cargo` is not on PATH; it is not a listed failure.

Nothing was left unfixed.
