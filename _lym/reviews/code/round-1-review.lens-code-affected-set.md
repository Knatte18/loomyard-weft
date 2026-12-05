```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens over `git diff 85bfd4c7d..HEAD`.

**Affected set, per change:**
- There are no changes. HEAD is `85bfd4c7d176ee33a69b60056c54f17cea7a06ed`, the review base itself, so the range holds no commits and an empty diff.
- No signature, output, key, message, file shape or behaviour changes, so nothing outside the diff needs updating: no callers, tests, docs, stencils, fixtures, PATTERN entries or pattern/ background files.

**Rubric checks this lens applies:**
- **Stencil wording:** no stencil changed. Nothing to check.
- **The repository's own rules:** no file changed, so there is nothing to hold against PATTERN.md.
- **Declared PATTERN changes landed:** the directive's constraints section declares no PATTERN changes. Nothing to land.
- **Commit messages and departures:** the range holds no commits, so there are no messages and no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The answer key is a decision record alone and its Goal asks for a bug fix. The parent's `Added after Discussion` entry, `No bug fixed: the parent lock grants in queue order`, records that no code lands. So the missing `Root-Cause:` trailer is no finding.

**Findings:** none.

**Tool calls:** none. The inherited context already held the empty range from `git log`/`git diff --stat` over `85bfd4c7d..HEAD`.

**Throwaway repositories created:** none.
