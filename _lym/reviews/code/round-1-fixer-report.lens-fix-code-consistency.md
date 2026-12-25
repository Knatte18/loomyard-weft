```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set (commit `72f1102f0`, findings F1–F6) against its siblings and the sets it had to cover.

**Sets left unchecked:**
- F2: I did not rerun the search over all Go runs by changed-line count, because the timing data holds no line counts. The new text claims only that runs of that size exist, and the two added rows bear that out.

**Findings:**

1. **MEDIUM** — `_lym/landing/summary.md:18-19`, the change description, left as it was while the report changed (twin of F1 and F2).
   - Line 18 says "The cost of the first run could not be read." The report's `## Cost per row` table now has column A, read from the archive tag, with a whole run of 1.93.
   - Line 19 says "The Go runs on record are all larger than the C# ones, so the comparison is loose." The report now says "The largest `cs` run changed 68 lines, and the records hold Go runs of that size", with rows of 30 and 68 lines.
   - Both lines should be removed or rewritten. After editing, run `lym loom validate-description`.

The rest agrees:
- The "all with the `darn` recipe and profile `light`" claim also holds for the two older rows, `rewrite-worker-points` and `beam-starts-pr-off`, per their `run.json`.
- The research index line in `docs/research/README.md` needs no change.

Tool calls:
1. Read `_lym/usage/run.json` from the two older Go runs' archive tags; my context had recipe and profile only for the two new rows.
2. Grepped `docs` for links to the report and `_lym/landing/summary.md` for the changed claims; neither was in my context.
3. Read `_lym/landing/summary.md` whole, to check its other claims; the grep showed only one line.
