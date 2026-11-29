```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`dropProtocolKeysFromConfigEnvList`, the new unset calls and the new test code).

no findings

I traced these by reading the code; I did not run any of it.

- **List filter:** an unset or non-numeric count is left alone. A trace2-only list is kept as it was. With a `protocol.*` entry followed by another key, the other key moves to index 0 and the count becomes 1.
- **Test against each defect:**
  - With the `GIT_ALLOW_PROTOCOL` unset removed, the helper fails its environment check.
  - With either the `GIT_CONFIG_PARAMETERS` unset or the protocol filter removed, `HTTPIsRefused` connects and fails.
  - With a kept entry dropped or not renumbered, the `gitkit.kept` check fails, and the helper exits non-zero even though the row's pass line is printed.
- **Re-execution:** the `-test.run` filter excludes `InheritedOverridesAreCleared`, so the helper cannot recurse. The appended variables override any inherited duplicates.

Tool calls: none; the context held everything this lens needed.
