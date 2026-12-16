```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F2 proposal as carried out in commit f18b5b663.

I found no case where the proposal is wrong or breaks something:

- The exported seams with allowlist entries fit `pattern/PATTERN-test-only-code.md:15-17`. They swap `gitexec`'s own state, which no kit can reach.
- Changing the process-global gate and probe is safe in this test, because it is not parallel.
- The `github.com` origin reaches no network, because the hermetic git environment refuses the https transport.

**LOW, noted outside my lens**
- **Changed text:** the file header of `internal/gitrepo/remoterefslock_integration_test.go` (lines 1-3).
- **Summary:** the header does not mention the host wait that the file now covers.
- **Evidence:** it still reads "It checks that the pause gate is passed before the lock is taken and that fetch and pull methods wait on the lock." The extended test also pins that the host wait is slept before the lock and that none is slept under it.

Tool calls:
- One `grep` of the pattern docs for the test-only-code rule, because my context did not show it.
- One `Read` of `pattern/PATTERN-test-only-code.md`, because my context held only the `grep` hits.

I created no throwaway repository.
