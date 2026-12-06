```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F2, F3, F4, F5, F6, F7) through the fix-proposal lens.

**LOW: the change description overclaims how the hooks page was read.**
- Changed text: `_lym/landing/summary.md`, the "Fields confirmed verbatim" decision, which says "Claude Code's hooks reference, read whole, names ...".
- The fetch agent's report says it did not read the last 20,063 characters of the page, from offset 279900. It read the PreToolUse input section verbatim.
- The `query` and `url` confirmation holds, since the per-tool field tables are in the part that was read.
- "Read whole" is false. The review's fix asked for the page read whole, so a reader will take the claim as met. Reword it to "its PreToolUse input section, read verbatim".

No finding against the other proposals, each checked with a concrete case:
- **F7 (`null` target):**
  - An empty or `{}` tool input compacts to `{}`, which is non-empty, so `null` is not substituted.
  - An explicit JSON `null` compacts to `null`, the same value.
  - The substitution fires only for a tool input that is absent from the payload.
  - The new `TestWebLookup` row covers that case and was red-checked.
- **F5 (moving the opened-document assertion into `checkOpenCreelFiles`):**
  - The run-document half is now pinned by the settings golden regenerated in `9b5e665c7`.
  - The opened document is pinned by the new matcher, command and async assertion.
  - The opened-document test failed with `Async:false` in the red-check.
- **F6 ("in a hub"):** it agrees with the existing sentence that an engine told no board directory writes the status line alone.
- **F4 (web-log-only replay):**
  - The red-check showed the test fails when a missing record entry wipes the record.
  - A rewrite of identical bytes would go undetected, but it changes no data.
- **F3 (blast radius `hub`):** `lym loom validate-description` accepted the value.

Further tool calls: none.
