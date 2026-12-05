```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Searches, one per finding:
- **F1:** `data/` holds nine files, three each of folders, netprobe and proxyprobe. No other "twelve" or "12 runs" wording remains in the summary, the report or the index.
- **F2:** the outcome text is now the same at `docs/research/README.md:322` and in the report preamble at line 9. The summary has no outcome text of its own.
- **F3:** the Go 1.24 claim appears only at report line 98, now with the link. The summary's Findings section makes no Go or curl default claim.
- **F4:** the remaining "refused" hits are the folders table's Landlock permission-denied cells, which the review did not flag. No other `dig +tcp` "refused" wording exists.

Tool calls:
1. Listed `data/` and grepped for "twelve" and "12 runs" in the summary, report and index. My context did not show the data directory's contents or the other files' text.
2. Grepped the report, index and summary for "refused", "go 1.24", "multipath tcp by default" and "unaddressed", to find every twin of F2, F3 and F4. My context did not show the index's current text.

I created no throwaway repositories.
