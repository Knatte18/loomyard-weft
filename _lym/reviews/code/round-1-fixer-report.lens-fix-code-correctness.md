```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F2–F4 change set (the `RenderProgress` guard, the flattening of rename fields, and the test row).

no findings

What I traced:
- **Guard:** a `done` batch with a digest prints its status line and the three lists. A `done` batch with no digest, and a `failed`, `stuck` or `dead` batch, prints the bare line. Waiting batches are handled before the guard.
- **Flattening:** the test's `"holds a key\n04-webster-templates: done\n"` renders as `holds a key 04-webster-templates: done`. A reason that is only whitespace renders as `()`.
- **Callers:** `RenderProgress`'s signature is unchanged. Among non-test code, the grep in context shows only `RenderMasterPrompt` calling it.
- **Tests against the defect:** without the guard, the `failed` batch 3 would add three `none` lines. Without the flattening, the reason's newlines would appear in the output. Either way the exact-equality row fails. I reasoned this from the code and did not run it.
- **Call failures:** the changed code makes no call that can fail.

Tool calls: none.
