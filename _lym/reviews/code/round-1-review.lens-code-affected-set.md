```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens over the empty diff `b9333ae2..HEAD`.

**Affected set, per change:**
- There are no changes. `git log` and `git diff --stat b9333ae2c44b9119d648b77a576a67f4a2e06b5d..HEAD` both printed nothing, and HEAD is `b9333ae2c`, the base itself. `git status --porcelain` printed nothing, so no tracked file has uncommitted changes either.
- No signature, output, key, message, file shape or behaviour changed, so no caller, test, doc, stencil, fixture or rule document has to follow.
- **Stencil wording:** the diff changes no stencil, so nothing to check.
- **The repository's own rules:** no code changed, so no PATTERN entry is touched.
- **Declared PATTERN changes landed:** this round's constraints section declares no PATTERN changes, so nothing has to land.
- **Commit messages and departures:** the range has no commits, so there are no trailers or messages to judge.

**Findings:** none.

**Tool calls:** none. Throwaway repositories created: none.
