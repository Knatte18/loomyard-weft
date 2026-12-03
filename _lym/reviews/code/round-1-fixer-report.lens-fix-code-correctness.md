```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens on the F1 change, a single added `- Bound:` line in `pattern/PATTERN-file-length.md`.

No findings.

The change adds no code, function, branch, signature or test. The added line states that the guard cannot tell a new ratchet entry from an old one. The review's evidence supports this: `fileLengthFailures` checks each file against whatever entry the map holds, so a new file with its own entry passes. The line sits under `## Enforcement`, as the fix key asked, and the lines before it are unchanged.

Tool calls made: none. My context already held the changed file and the review.

Throwaway repositories created: none.
