```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Lens fix-affected-set: I checked the sets that F1, F2, F3 and F5 premise on, one search each (F4 and F5 rest on a single site).

- **F1 and F2 (claim sites):** a grep of `*.md` and `*.go` for "fraction of a microsecond", "no cost beyond", "new-binary runs" and "thousands of files" finds only the rewritten finding 3 heading in `docs/research/platform/landlock-cost-2026-12.md:98`. No other file repeats the old claims.
- **F3 (the 3 ms source):** the link to `gate-test-xdr.md` appears in the research index and elsewhere. The index entry at `docs/research/README.md:313` makes no per-start claim, so nothing else credits the 3 ms to that file.

Unchecked: F4 and F5, because each is a single-site wording fix.

Tool calls:
1. `grep` over the repository for the old claim phrases and for references to the report and `gate-test-xdr`. My context lacked any search of files outside the three the fixer edited.

I created no throwaway repositories.
