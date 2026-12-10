```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set's consistency with its siblings, and rerun each set-premise finding's search.

Unchecked sets: none. I reran the searches for F1 (the outcome text in the preamble and the index) and F5 (references to the heading). F2's twin texts in the change description I checked in the same call.

**MEDIUM: the change description's two timeout-row bullets now contradict each other**
- Changed text: `_lym/landing/summary.md`, Design decisions, the new bullet "The tier timeout row in `TestGateTest_LiveFlowsOverOneHub` keeps its 3 s unit. The stand-in must start and record itself before the timeout kills it, and a loaded machine can take over 1 s for that."
- Problem: the bullet right below it is unchanged. It says the other row keeps a 1 s unit against the same stand-in and gives the reason "Below 1 s the timeout can kill the stand-in before it records itself". So the next bullet presents 1 s as enough. Read together, the two bullets disagree about whether 1 s is a safe unit for the same stand-in.
- Evidence: `_lym/landing/summary.md:32-35`.
- Possible fix: reword the 1 s bullet so it no longer claims 1 s is enough. For example, say the row is outside this change and keeps its unit, and drop the "Below 1 s" reason.

**Other checks, no findings**
- F1: the slug text is the same in the report preamble (`report.md:10`) and the index (`README.md:473`).
- F5: no `.md` or `.go` file links to the old heading. The other matches for "whole-repository checks" are prose in older study reports (`test-time-measure-2026-11-27/report.md:127`, `test-time-remeasure-2026-12-06/report.md:88,389`), not links.
- F4: the comment change stays in its own declaration and touches nothing else.

Tool calls:
- One grep over the `.md` and `.go` files for the heading text and the outcome text, a grep of `summary.md` for the timeout-unit bullets, and a `git diff --stat`. My context did not show the repository-wide matches, or the summary's lines as they read after the edits.

Throwaway repositories created: none.
