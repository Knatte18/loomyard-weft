```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings and the sets the findings cover.

**Sets left unchecked**
- F3: I confirmed only that the holder tests named in the dobby-cut message exist. I did not check, assertion by assertion, that each listed test with a named holder is held as strictly.

**Findings**
- `LOW`: the `Loosened-Check: TestTidyPrompt` trailer in the F3 commit (6bffc7d6c) leaves out one removed assertion.
  - The deleted test called `stencilkit.RequireEditDirectiveOf(t, stencils, prompt, "claude", "codex")` on the claude prompt.
  - The only call of that helper I found in `internal/dobbyengine/tidy_test.go` is at line 116, and it checks the codex direction.
  - The trailer lists `TidySpec`'s fields, the report path, the parent and the unfilled-marker check, but not the claude edit directive.
  - I did not check whether `internal/shuttleparity` asserts it for this producer. If it does not, the trailer needs that clause, added in a later commit.

The other sets agree with the change:
- F5: every rig field I probed has a writer. The field-by-field script printed nothing, and I did not confirm that it parsed the structs, so I relied on per-name counts for a sample of fields.
- F6: no stale `fetchEnd` two-result use remains.
- F4: the search found no remaining reference to the deleted test or rows.

Throwaway repositories created: none.

Tool calls:
1. Looped over both rig files for never-assigned fields, because my context held no field-by-field writer list.
2. Searched for stale names of the deleted test, rows and `fetchEnd`, because my context had no repo-wide search for them.
3. Counted writers per sampled rig field, because call 1's empty output proved nothing by itself.
4. Searched for the holder tests named in the dobby-cut message and the edit-directive calls, because my context had not shown that those tests exist.
