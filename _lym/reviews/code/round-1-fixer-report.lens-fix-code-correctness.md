```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix through the code-correctness lens. The fix changed no Go code, only `PATTERN.md`, the spec, the stencil and the summary.

No findings.

- **Entry length cap.** The longest rewritten entry is `PATTERN-tent-exits`, which grew by 13 characters, so its rule text is about 230 characters. The review put the prior maximum at 217 characters, and the cap is 280. The `PATTERN-cli-cobra`, `PATTERN-hub-view` and `PATTERN-run-relay` entries are each under 200 characters.
- **Byte figures.** `wc -c PATTERN.md` gave 13,470 bytes. 15,564 − 13,470 = 2,094, which matches the summary and stays above the 2,048-byte (2 KiB) floor the review checked.
- **Changed signatures and callers.** None changed. The entry IDs, `(test)` markers and background links are untouched, and the `--guards` gate passed.
- **Tests.** The fix added none, so there is nothing to red-check.

I made no further tool calls and created no throwaway repositories.
