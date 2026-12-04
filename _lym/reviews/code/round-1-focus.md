---
round: 1
focus:
  - "internal/testkit/llmkit/llmkit_test.go, skipRecorder: does embedding a nil-safe testing.TB and overriding only Helper and Skipf keep Claude's other calls (Setenv, Logf, Fatalf, Cleanup) from panicking or leaking onto the wrong test, and does Goexit in the helper goroutine always reach close(done)?"
  - "internal/testkit/llmkit/llmkit_test.go, TestClaude: does the 'neither skips' case still prove a real skip for a missing claude would be recorded, now that Claude's skip never reaches the test; is the expected reason string independent of the code's own message?"
  - "internal/testkit/llmkit/llmkit.go, Claude signature change from *testing.T to testing.TB: do all callers across the repo still compile and behave the same, including callers passing a nil or non-T value?"
  - "Decision record Done-when: does the diff make a full tier2 farm run with llmkit finish without the missing-program skip, while a real skip for a missing claude elsewhere still counts? Check the doc comment of Claude and the commit's Root-Cause trailer against the diff."
---

Round 1 seed from the decision record (Goal only) and the single-commit diff over `d300ca2e2`.
