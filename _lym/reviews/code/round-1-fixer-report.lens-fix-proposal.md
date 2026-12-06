```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- **F1:** `StartFarm` sets `CLONE_NEWUSER`, so its failure text is unchanged. `StartUnprivilegedFarm` sets only `Setsid`, so it now gets the plain message. `tb.Fatalf` ends the goroutine, so the second `Fatalf` is unreachable after the first. No test or document asserts the old message text.
- **F2:** The new wording in `internal/testkit/lymbin/lymbin.go:6-7` matches `pattern/PATTERN-test-isolation.md:193` word for word, so the two documents no longer disagree.

Calls made (no throwaway repositories created):
1. Grepped the Go and markdown files for the message and the "no capability" wording. My context did not show whether any test asserts the message or whether `PATTERN-test-isolation.md` holds the same wording.
