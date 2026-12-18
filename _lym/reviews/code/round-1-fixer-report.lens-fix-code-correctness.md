```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens `fix-code-correctness`).

no findings

I traced these cases, and each gave the intended result:
- a killed binary that never closed;
- a cached package that replayed its tests;
- a package with no test files;
- a failed build;
- the three scripted rows where the moved test passes, fails or skips again.

I made no tool calls and created no throwaway repositories.
