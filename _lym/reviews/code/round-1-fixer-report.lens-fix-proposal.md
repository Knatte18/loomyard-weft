```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer applied (F1–F5, F7, NIT1, and the proposed part of F6).

**Findings**

1. **LOW** — `docs/research/platform/landlock-trials-2026-12.md`, section 3, closing paragraph (F1's proposed sentence): "which of the two domains it runs in is not measured" has no clear antecedent.
   - The paragraph names only the attach client.
   - The section above it has three domains: the server's, an ungranted sibling and a granted sibling.
   - The new open-questions bullet names the pair ("the attach client's domain or the server's"), but this sentence does not.

2. **LOW** — same report, design table, the missing-path row (F2's proposed row): the "Assumption" cell now states a fact about `open(O_PATH)`, still tagged "(D3)" and answered "yes".
   - The review's own F2 premise gives D3's assumption as "the area's ruleset fails loud on a missing path at start", and no trial measures that.
   - A reader of the "Where the design holds or differs" table would take D3 to be partly confirmed by a statement D3 is not shown to make.
   - The unmeasured D3 property appears only in the "Holds" cell. It is missing from the "These questions stay open" list and from the summary's twin list, which the fix did extend for the other newly unmeasured point (the `-E` command's domain).

3. **LOW** — `docs/research/platform/landlock-trials/run.sh`, `here=$(cd "$(dirname "$0")" && pwd)` (F5's proposed line): an exported `CDPATH` can corrupt `here`.
   - With the documented call `sh docs/research/platform/landlock-trials/run.sh`, `dirname` gives a relative path that does not start with `.` or `..`.
   - POSIX `cd` searches `CDPATH` for such a path, and on a hit through a non-empty entry such as `.` it prints the directory to stdout.
   - `here` would then hold two lines, and `git -C "$here"` would fail.
   - The replaced `git rev-parse` line did not have this exposure.
   - `CDPATH= cd -- "$(dirname "$0")"` closes it.
   - This rests on POSIX `cd` semantics; I did not run it.

I built no breaking case against the proposals for F3, F4, F7 or NIT1, or against the proposed part of F6.

Further tool calls: none. No throwaway repository was created.
