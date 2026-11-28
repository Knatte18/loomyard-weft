```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F2–F5) that the fixer carried out.

**MEDIUM**
- **Changed text:** `internal/gitkit/hermetic.go:20-21` (godoc of `HermeticGitEnv`), with its twins at `internal/gitkit/doc.go:37-38` and `pattern/PATTERN-test-isolation.md` lines 10-12.
- **Summary:** F2's proposal to leave godoc lines 20-21 "as they are … correct" is wrong for the second half of the sentence. A hosted `http://` origin is still reached.
- **Evidence:**
  - The sentences read "so a git that reaches for a hosted origin fails at once" (`hermetic.go:21`), "so a test that wires a real push to a hosted origin fails at once" (`doc.go:38`) and "a test that wires a real push to a hosted origin fails at once" (PATTERN).
  - `GIT_ALLOW_PROTOCOL` is `file:ext:http` (`hermetic.go:78`), so a push to `http://&lt;host&gt;/repo.git` is allowed and connects.
  - F2's own issue says these claims are "false for an `http://` origin on any host".
- **Scope of the fix:** the fixer rewrote the first line of the `hermetic.go` and `doc.go` sentences and the PATTERN lead, and left the unbounded "hosted origin" consequence. Naming "an https or ssh origin" in all three would hold under either F1 ruling.

No other findings on the proposals for F2 (header line and rename), F3, F4 or F5.

Tool calls: none.
