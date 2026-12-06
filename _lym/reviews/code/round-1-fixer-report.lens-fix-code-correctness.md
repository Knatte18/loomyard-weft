```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens. The change set is docs only (one file move, a preamble edit, a ratio cell, an index entry), with no code, signatures or tests.

No findings.

One thing worth a look outside this lens: the moved report's relative links. I did not check whether any other link in `docs/research/raddle/raddle-stencil-tune.md` points to a path relative to `docs/research/`. The fixer's earlier grep for `raddle-stencil-tune` found no other references to the old path, and I made no further call to check.

Further tool calls: none, because my context already held the changed text.
