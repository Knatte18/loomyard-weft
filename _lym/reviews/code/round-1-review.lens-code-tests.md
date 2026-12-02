```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff's tests.

**Critical behaviours and the tests that pin them**

1. `TestMain`'s `seedAccountHome` gives auto worktree creates a home with account 1 and a login, so the registry seeds from it rather than from the machine's home.
   - Pinned by: the package's own auto-creating tier1 tests, the 13 the Goal names, which go through `CreateWorktree`.
   - Since the change, every run reads only the seeded home. A seed that broke (no account dir, no credentials file, or HOME not set) makes those creates refuse with `no account number is registered on this machine` or a no-login refusal on every machine. A check that admits that failure is no check, so those tests are the test.
   - Undetected break: reverting HOME to the real home passes on a machine with a login and fails on the farm. The Sketch says this cannot have a red-first test.
   - Not critical in the rubric's sense: it lands no wrong code, loses no data and corrupts no record or run state. A missing dedicated test is no finding.
2. `seedAccountHome`'s error path (exit 1 with a message) is a single refusal branch, not critical, so there is no finding.

No tests were added or changed, so nothing is redundant, narrow, tautological or loosened.

**Findings:** none.

**Tool calls:** none.

**Throwaway repositories created:** none.
